# Session 01 — Orientation, sockets/TCP, thread-per-connection

**Date:** 2026-12-01
**Budget:** ~2.5 h (of the 10 h total)
**Mode:** explain -> live lab -> quiz. No source edits.

## Goal

Place every component, then read `ProxyCore::start()` closely enough to explain the syscall
lifecycle and the two-thread relay.

## Live experiment (actual run)

```bash
./build-host/dummy_backend 19001 &
./build-host/dummy_backend 19002 &
./build-host/loadbalancer -p 18080 -a round_robin -h 60 \
  -b 127.0.0.1:19001 -b 127.0.0.1:19002 &
for i in $(seq 1 6); do curl -s -D - -o /dev/null http://127.0.0.1:18080/; done
kill -USR1 <loadbalancer-pid>
```

Observed:

- Backends alternated: `19002, 19001, 19002, 19001, 19002, 19001`.
- `SIGUSR1` stats: `19001` selections `4`, `19002` selections `3` (7 for 6 curls).
- `Active Conns: 0` on both after the curls exited.
- `ss` showed `TIME-WAIT` on both `client -> :18080` and `proxy -> :1900x` sockets.
- The startup log lines were interleaved and partially corrupted.

## Follow-up: learner's independent run (2026-12-02)

The learner started the same binaries and ran six curls without a `/dev/tcp/18080` readiness
probe. Result: `19001, 19002, 19001, 19002, 19001, 19002`; stats `3 / 3`.

Both runs are correct. The first run's readiness probe was itself a proxied TCP connection, so
it consumed round-robin index 0 (`19001`); curl #1 then received index 1 (`19002`). With no
probe, curl #1 receives index 0. That single extra accepted connection is the entire difference
(7 vs 6 total selections). Routing is deterministic given the ordered list of accepted
connections, but it is stateful: the mapping depends on how many connections came before.

## Why each observation matters

1. **Selection is per TCP connection, not per HTTP request.** The extra selection is the
   `/dev/tcp/127.0.0.1/18080` readiness probe used to wait for the listener. It was a real
   proxied connection, so it consumed round-robin index 0 (`19001`); curl #1 therefore got
   index 1 (`19002`).
2. **`backend_selections` != successful connections.** The algorithm increments it at selection
   time, before the upstream connect is attempted.
3. **`active_connections` is a gauge.** It rises when a live session starts and falls on cleanup,
   so it reads 0 after clients disconnect. It is not a request counter.
4. **There are two independent TCP connections per proxied session:** client -> proxy and
   proxy -> backend. `TIME-WAIT` on both sides is expected.
5. **`std::cerr` writes from multiple threads interleave.** The `LOG_*` macros expand to several
   `<<` operations; there is no per-line lock.

## The syscall lifecycle (`src/proxy_core/proxy_core.cpp`)

| Call | Line | Meaning |
| --- | --- | --- |
| `socket(AF_INET, SOCK_STREAM, 0)` | 36 | Allocate an fd + kernel TCP socket object |
| `setsockopt(SO_REUSEADDR/SO_REUSEPORT)` | 46-47 | Restart-friendly bind; allow multiple listeners on one port |
| `bind(0.0.0.0:port)` | 55 | Name the socket |
| `listen(SOMAXCONN)` | 61 | Passive socket; kernel queues pending handshakes |
| `accept()` | 75 | Block until a completed handshake; returns a **new** fd |
| `connect()` (upstream) | 116 | Initiate TCP to the selected backend |
| `poll(POLLOUT, 250ms)` | 121 | Bound the wait for a nonblocking connect |
| `std::thread(...)` | 85, 165 | One handler thread + one reverse relay thread |
| `shutdown(fd, SHUT_WR)` | 222 | Send FIN but keep the read side open (half-close) |
| `close(fd)` | 17-18 | Release the descriptor; does **not** wake a blocked `recv` in another thread |

Key points:

- The listening fd is not the connection fd. `accept()` creates a fresh fd per client.
- `connect()` is made nonblocking only for the wait, then the original flags are restored
  because the relay is the blocking baseline.
- `shutdown()` operates on the TCP connection; `close()` only removes an fd table entry.
  That is why the relay calls `shutdown` to unblock the peer thread.
- `SIGPIPE` is ignored in `main.cpp:40`, so `send()` to a closed peer returns `EPIPE` instead
  of killing the process.

## The thread-per-connection model

`src/proxy_core/proxy_core.cpp:177` (`relay_traffic`) runs one blocking loop per direction.
`ConnectionTracker` (`proxy_core.h:8`) is held by both directions through a `shared_ptr`; the
last release runs its destructor, which closes both fds and decrements `active_connections`
exactly once. Partial sends are handled by an inner `while (bytes_sent < bytes_read)` loop.

Cost: approximately two relay threads per connection, plus accept/health/stats threads. The
project's own idle sweep shows the consequence: 10,000 idle connections -> 18,429 threads and
~150.9 GB of **virtual** address space (reserved stacks, not resident RAM).

## C++ notes from this session

- `std::thread` + lambda capture: the handler captures `this`, `client_fd`, `client_ip` by value.
- `std::shared_ptr` refcount: the tracker dies only when both relay threads drop their copy.
- `std::atomic<int>::fetch_add/fetch_sub`: the connection gauge and selection counter.
- `std::system_error` catch around thread creation: thread creation can fail; the fd still needs
  closing.
- `errno`, `EINTR`, `EAGAIN`, `EINPROGRESS`: return codes carry the state, not exceptions.

## Clarification — why `poll()` is still correct with thousands of open sockets

- `poll`'s cost is O(n) in the fds **passed to that call**, not in the process's open fds. The
  health checker passes exactly one fd, so the cost is constant regardless of proxy load.
- The old `select` failure was an fd-**number** limit (`FD_SETSIZE = 1024`), not a count or
  complexity issue: `FD_SET(30000, &set)` overflows a fixed bitmap even with n=1.
- The data path already uses `epoll_wait` for the many sockets; `poll` appears only in single-fd
  timeout waits (`health_checker.cpp:62`, `proxy_core.cpp:121`).
- Rule of thumb: `select`/`poll` for a few fds; `epoll` for many. The threaded core's scaling
  limit is one thread per connection, not `poll` itself.
- Caveat: sequential probes with a 2 s timeout per backend would not scale to thousands of
  backends; that case needs nonblocking probes in an `epoll` loop with timers.

### need attention after grilling

- like if it is only for 3 backends then it is not performant scalable loadbalancer at all.

## Questions asked (learner answers)

1. `join()` vs `detach()`?
   - answer: _(pending)_
2. Nonblocking `recv()` with no data — return value and why it enables one thread for many sockets?
   - answer: _(pending)_
3. L4 vs L7 load balancing in one sentence?
   - answer: _(pending)_
4. Prediction: if the proxy starts with an empty connection count and the **first** connection
   is a real curl (no readiness probe), which backend gets it? Why did our run differ?
   - answer: _(pending)_

## Next

Finish S1: TCP state transitions (`LISTEN`, `ESTABLISHED`, `CLOSE_WAIT`, `TIME_WAIT`), FIN vs RST,
and the partial-send / half-close drill. Then S2.
