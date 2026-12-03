# Interview question bank — this project

**Date:** 2026-12-03
**Status:** living notes. Answers are model answers, not scripts; revise them as understanding
deepens. New questions get appended after each session.

## 1. "Walk me through what this project does."

It is a Layer-4 TCP proxy in C++17. It accepts a client connection, chooses one backend from a
configured pool using one of three policies, opens an upstream TCP connection, and relays bytes
in both directions. The same routing and health components drive two engines: a blocking
thread-per-connection core and a nonblocking `epoll` core. A background thread probes backend
reachability, and a benchmark harness compares throughput, idle capacity, failover, and
half-close behavior. It is a learning project, not a production proxy.

## 2. "L4 vs L7 load balancing?"

L4 decides from IP, port, and protocol and forwards the TCP stream without parsing it. It is
cheap, protocol-agnostic, and can pass TLS through untouched. L7 parses the application protocol
and can route by URL, header, or cookie, retry individual requests, and terminate TLS, at higher
CPU cost. This project is L4: it never parses HTTP. HTTP appears only in the test backend and the
benchmark client.

## 3. "Thread-per-connection vs epoll — trade-offs?"

The threaded core is simple: each connection gets a handler thread plus a reverse relay thread,
and blocking `recv`/`send` keeps the code linear. The cost is two threads per connection: stack
address space, scheduler work, and context switches. The epoll core uses one thread for many
nonblocking sockets, stores per-connection state in a `Session`, and uses level-triggered
readiness. It scales idle connections far better, but the state machine, partial writes, and
half-close handling are more complex.

## 4. "Why detach the relay threads, and how do you avoid double-decrementing the backend count?"

The relay threads are detached because nobody waits for a connection to finish. To avoid two
threads each decrementing `active_connections`, both directions share a
`std::shared_ptr<ConnectionTracker>`. When the last relay drops its copy, the tracker's
destructor closes both fds and decrements the counter exactly once. The `shared_ptr` is the
lifetime mechanism; `detach()` is safe only because the tracker and the `Backend` pool outlive
the threads.

## 5. "Why `shutdown()` instead of `close()` when one direction ends?"

`close()` removes an fd table entry; it does not reliably wake a thread blocked in `recv()` on
the same socket. `shutdown(fd, SHUT_WR)` sends a FIN and leaves the read side open, which is
exactly half-close: "I am done sending, but I can still receive." On a fatal error, the code
calls `shutdown(..., SHUT_RDWR)` on both sockets to unblock the peer thread and tear down.

## 6. "Why atomics in some places and a mutex in another?"

Atomics fit single independent values: backend status, the round-robin cursor, and per-backend
counters. Least connections needs a **consistent multi-backend snapshot**: it scans every
backend and picks a minimum, so a mutex serializes the scan. The counters stay atomic because
they are updated by session setup/teardown outside that mutex. It is still best-effort: counts
can change immediately after the scan.

## 7. "Compare round robin, least connections, and consistent hashing."

Round robin cycles through the pool. It is trivial and even when backends are equal, but ignores
current load. Least connections picks the smallest active count; it adapts to slow or uneven
backends, but the count lags the decision and a burst can pile onto one node. Consistent hashing
maps a client to a ring position so the same client tends to hit the same backend, which helps
session affinity and cache locality. Virtual nodes smooth the distribution. Its key property is
that membership changes remap only a fraction of clients; naive `hash % N` remaps almost
everything.

## 8. "Active vs passive health checks, and why not retry an established stream?"

Active checks are periodic probes from a background thread; here they are TCP connects, so they
test reachability, not application correctness. Passive failover reacts to a real initial connect
failure, marks the backend down, and tries another backend. The code deliberately does **not**
retry after bytes have flowed: replaying an opaque TCP stream could duplicate or lose
application data, because the proxy cannot know what the backend already processed. Retry is
sound only at connection establishment, before payload.

## 9. "What does `-w 4` actually do?"

It starts four independent `EpollCore` workers, each with its own listening socket, epoll
instance, and event loop. All bind port 8080 with `SO_REUSEPORT`, so the kernel distributes
incoming connections among them. The algorithm object, backend pool, and health checker are
shared process-wide. It is not a thread pool over one loop, and it is not work-stealing. The
current code pins worker `i` to CPU `i`.

## 10. "Why only arm `EPOLLOUT` when a buffer is non-empty?"

A writable socket is almost always writable, so subscribing to `EPOLLOUT` unconditionally makes
`epoll_wait` return immediately every time and spins the CPU. The code arms `EPOLLOUT` only when
there are queued bytes to flush, or while an async connect is pending (where writability signals
completion). When the buffer drains, it disarms `EPOLLOUT` again. This is level-triggered
backpressure: stop reading when the destination queue is full.

## 11. "How do you read the benchmark results?"

`wrk` reports throughput and latency percentiles. The direct-backend control isolates client and
backend cost; the four-worker epoll mode has the highest RPS; thread-per-connection has far more
context switches and a much larger memory footprint as connections grow. But the numbers come
from a Debug build, one repetition per cell, a loopback network, and a tiny dummy backend. So
they are useful for comparing implementation choices on this host, not for claiming production
capacity. Also note that "pinned CPU set busy" is host CPU time for those CPUs, not the proxy
process's CPU time.

## 12. "What would you improve?"

Concrete next steps: run a Release build with multiple repetitions and confidence intervals;
add an edge-triggered or more careful backpressure path for the pending-connect/full-buffer case;
make the hash ring dynamic with a stable hash function; add an HTTP health endpoint for
application correctness; reserve least-connections slots at selection time; replace `inet_ntoa`;
add structured logging and graceful shutdown; and add automated unit/integration tests for the
session state machine.

## Questions to add after later sessions

- Walk through `EpollCore`'s session lifecycle from `accept` to `close`.
- What happens to `active_connections` if the upstream connect fails?
- Why is `Buffer` allocated lazily and freed on drain?
- How would you add weight to round robin or least connections?
- How would you measure tail latency correctly under a closed-loop load generator?
