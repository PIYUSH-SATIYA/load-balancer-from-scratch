# Codebase gotchas and audit notes

**Date:** 2026-12-03
**Status:** reading notes. These describe the current code; they are learning targets, not a
claim that everything must be fixed. No source changes.

File:line references are to `f499ebf` (master at the time of writing).

## Summary

| # | Area | Where | Issue / trap |
|---|---|---|---|
| 1 | Client IP | `proxy_core.cpp:81` | `inet_ntoa` returns a static buffer; not reentrant |
| 2 | Round robin | `round_robin.cpp:13` | counter advances once per loop iteration, not per connection |
| 3 | Least connections | `least_connections.cpp:20`, `proxy_core.cpp:160`, `epoll_core.cpp:322` | count rises only after connect; a burst can pick the same backend |
| 4 | Consistent hashing | `consistent_hashing.cpp:4-22,24-64` | static ring; `std::hash` is not portable or stable |
| 5 | Epoll backpressure | `epoll_core.cpp:126-162`, `:46-80` | pending connect + full buffer can leave `EPOLLIN` armed and spin |
| 6 | Build type | `CMakeLists.txt:11-13` | defaults to Debug (no `-O`); benchmark RPS is not Release capacity |
| 7 | Health checker | `health_checker.cpp:39-47,97-99` | DNS per probe; sequential sweeps; interval measured after the sweep |
| 8 | Stats signal | `main.cpp:19-34,61-66` | `sigwait` thread + global pointer; safe iostream, but global lifetime |
| 9 | Multi-worker | `main.cpp:47-57,80-91` | one algorithm object shared by all workers; contention point |
| 10 | Metrics semantics | `backend.h:20-22` | `backend_selections` != requests; `active_connections` is a gauge |
| 11 | Makefile | `Makefile:11` | `shell:` runs `bashi` (typo) |
| 12 | Host assumptions | `docker-compose.yml:40,64`; `run_bench.sh:31-35` | CPU pinning defaults assume a 12-CPU host |

## 1. `inet_ntoa` is not thread-safe

`ProxyCore` does `std::string client_ip = inet_ntoa(client_addr.sin_addr);` in the accept loop.

- `inet_ntoa` returns a pointer to a **static** buffer. A second call can overwrite the first.
- It is safe **here** because only the single accept thread calls it and the result is copied
  immediately into `std::string`.
- `EpollCore` uses `inet_ntop` with a caller-provided buffer instead. Prefer that, or
  `getnameinfo`.
- Lesson: "thread-safe" and "reentrant" are different; static storage is hidden shared state.

## 2. Round robin advances per iteration, not per connection

```cpp
for (size_t i = 0; i < backends.size(); ++i) {
    unsigned int index = counter.fetch_add(1) % backends.size();
    if (backends[index].status == BackendStatus::UP) return &backends[index];
}
```

- Each skipped `DOWN` backend consumes another counter value. So "one increment per connection"
  is false when the pool has down nodes.
- Distribution still works, but the sequence is not a clean `0, 1, 2, 0, ...`.
- `unsigned int` wraparound is defined; `%` introduces a negligible bias when the pool size does
  not divide `2^32`.
- Lesson: a counter incremented inside a retry loop is not the same as a connection counter.

## 3. Least connections is a snapshot, and the count lags the decision

- `LeastConnections` locks a mutex, scans `active_connections`, and returns the minimum.
- `active_connections` is incremented **after** the upstream connect succeeds
  (`proxy_core.cpp:160`, `epoll_core.cpp:322`), not at selection time.
- A burst of simultaneous connections can therefore all read the same counts and pick the same
  "least" backend. The mutex serializes the scan, but the count changes outside it.
- Ties resolve to the first backend in the configured vector.
- Lesson: if you want reservation semantics, increment at selection and roll back on failed
  connect; a snapshot is best-effort.

## 4. Consistent hashing is static and uses a non-portable hash

- The ring is built once in the constructor (`consistent_hashing.cpp:4-10`). There is no
  add/remove-backend path at runtime.
- `std::hash<std::string>` is implementation-defined. libstdc++ and libc++ can produce different
  values, and it is not a stable on-disk format. Do not use it for cross-process affinity.
- 100 virtual nodes per backend are hashed as `ip:port#i`.
- `lower_bound` walks clockwise; if the chosen backend is `DOWN`, it scans forward and wraps
  around; if every node is down, it returns `nullptr`.
- Lesson: consistent hashing is about **minimal remapping on membership change**, not about
  being "more random." This implementation demonstrates the ring, not dynamic membership.

## 5. Epoll backpressure edge case during a pending connect

- `handle_client_read` allocates `c2b_buffer` lazily and stores bytes from `recv`.
- If `backend_connected` is false, it buffers the bytes but **does not call**
  `update_session_epoll`.
- If the 16 KiB buffer fills while the connect is pending, the fd still has `EPOLLIN` armed.
  Level-triggered epoll keeps reporting it, and the handler returns early at
  `if (space == 0) return;`, so the loop can spin until the connect resolves.
- Trigger conditions: a slow or blackholed backend plus a client that sends more than 16 KiB
  before the connect completes.
- Fix idea (not applied): call `update_session_epoll` after buffering, or disarm `EPOLLIN` when
  the buffer is full. This is a good audit exercise.

## 6. The default build is Debug

- `CMakeLists.txt` sets `CMAKE_BUILD_TYPE Debug` when unset. Debug adds symbols and does not
  optimize.
- `docs/benchmark_report.md` explicitly says the absolute RPS numbers are not a Release-build
  capacity claim.
- For a fair capacity comparison, configure `-DCMAKE_BUILD_TYPE=Release` and label the run.
- Lesson: a benchmark is only comparable within the same build configuration.

## 7. Health checker cost model

- `check_backend` calls `getaddrinfo` on **every** probe (`health_checker.cpp:39-47`).
- Probes are sequential; each nonblocking connect gets a 2 s `poll` window
  (`health_checker.cpp:62`).
- The interval is a `sleep_for` **after the full sweep** (`:97-99`), not a per-backend deadline.
- For a handful of backends this is fine. For thousands, you need an event-driven probe scheduler
  with per-backend timers and cached addresses.
- The probe checks TCP reachability, not application correctness.

## 8. `SIGUSR1` stats: correct signal pattern, global lifetime

- `main.cpp` blocks `SIGUSR1` before starting threads (`:61-64`), then a normal thread uses
  `sigwait` (`:19-34`). This avoids calling `iostream` from an async signal handler.
- `global_backends` is a raw pointer to `config.backends`. It is valid for the process lifetime
  because `config` lives in `main`.
- The stats thread is detached and there is no shutdown handshake. Acceptable for a learning
  tool, not a clean lifecycle.

## 9. Multi-worker shares one algorithm object

- `main.cpp` creates one `std::shared_ptr<LbAlgorithm>` and passes the same object to every
  `EpollCore` worker (`:47-57`, `:80-91`).
- Round robin's atomic counter and least connections' mutex are therefore process-wide.
- Consistent hashing's ring is read-only after construction, so it is safe to share.
- Each worker has its own listener and epoll instance; `SO_REUSEPORT` makes the kernel distribute
  accepted connections.
- Lesson: "multi-worker" here is multiple independent event loops, not a thread pool over one
  loop. Shared policy state is a contention point.

## 10. `backend_selections` and `active_connections` are not request counts

- `backend_selections` increments at **selection** time, before the upstream connect is
  attempted. A failed connect still counts.
- `active_connections` increments after a successful connect and decrements on cleanup. It is a
  gauge, not a total.
- This is why `SIGUSR1` showed 7 selections for 6 curls: the readiness probe was the 7th accepted
  connection.
- Lesson: name counters by the event they count, not by the business concept you hope they
  represent.

## 11. Makefile typo

`Makefile:11` runs `docker-compose exec loadbalancer bashi`. It should be `bash`. Harmless unless
you use `make shell`.

## 12. CPU pinning defaults assume a 12-CPU host

- `docker-compose.yml` pins Nginx to CPU `0` and backends to `8-11`.
- `bench/run_bench.sh` pins proxy to `0` or `0-3`, load generator to `4-7`, backends to `8-11`.
- On a machine with fewer CPUs, `taskset` fails or the topology is wrong. Override
  `PIN_PROXY_1CORE`, `PIN_PROXY_4CORE`, `PIN_LOADGEN`, `PIN_BACKENDS`, `PIN_NGINX`.
- Lesson: benchmark scripts encode a host topology; document and override it.

## How to use this list

Pick one item per session, predict its observable effect, then verify with the existing binaries
and `/proc`, `ss`, `strace`, or `SIGUSR1`. Do not "fix" an item until you can explain the current
behavior and the trade-off of the fix.
