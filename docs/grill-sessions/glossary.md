# Glossary — terms used in this codebase

**Date:** 2026-12-03
**Use:** quick reference while reading the code and the session notes. Definitions are short and
practical, not textbook-complete.

## Networking and TCP

| Term | Meaning |
|---|---|
| **fd (file descriptor)** | Small integer the kernel uses to name an open resource (socket, file, epoll instance). `close(fd)` releases it. |
| **socket** | Kernel object representing one endpoint of a connection. Created with `socket(AF_INET, SOCK_STREAM, 0)`. |
| **bind** | Attach a socket to a local IP/port. `0.0.0.0:8080` means all interfaces. |
| **listen** | Mark a socket passive so the kernel queues incoming handshakes. |
| **accept** | Take one completed handshake from the backlog and return a **new** fd for that connection. |
| **connect** | Actively open a TCP connection to a remote IP/port. |
| **backlog** | Kernel queue of pending/completed handshakes for a listening socket. `SOMAXCONN` asks for the maximum. |
| **SYN / SYN-ACK / ACK** | The three-way handshake: client proposes, server accepts, client confirms. |
| **FIN** | Graceful shutdown of one direction. `recv()` returns `0` when the peer's FIN is consumed. |
| **RST** | Abrupt reset. `recv()`/`send()` return `-1` with `ECONNRESET`/`EPIPE`. |
| **half-close** | Closing only the write side (`shutdown(fd, SHUT_WR)`) while still reading. Used to signal "I'm done sending" without killing the reverse direction. |
| **TIME_WAIT** | State after the side that closes first sends its final ACK; the port is held briefly to absorb stray packets. |
| **CLOSE_WAIT** | The peer sent FIN; your application has not closed its side yet. A leak symptom if it accumulates. |
| **SO_REUSEADDR** | Allow binding a port that is in `TIME_WAIT`; makes restarts practical. |
| **SO_REUSEPORT** | Allow multiple sockets/processes to bind the same port; the kernel distributes incoming connections among them. Used by `-w N`. |
| **SIGPIPE / EPIPE** | Writing to a closed peer raises `SIGPIPE` (default: kill process). Ignoring it makes `send()` return `-1`/`EPIPE`. |
| **blocking / nonblocking** | Blocking calls sleep until progress; nonblocking calls return immediately with `EAGAIN` if they cannot progress. |
| **EAGAIN / EWOULDBLOCK** | `errno` when a nonblocking read/write has nothing to do **right now**. Same value on Linux. |
| **EINPROGRESS** | `errno` when a nonblocking `connect()` has started but not completed. Not used for `recv()`. |
| **errno** | Thread-local integer set by failing syscalls. Check it immediately; other calls can overwrite it. |
| **poll** | Wait for readiness on a small set of fds. Cost is O(number of fds passed to that call). |
| **epoll** | Linux readiness API for many fds: register once, then `epoll_wait` returns the ready subset. |
| **level-triggered** | epoll reports an fd as long as it remains ready (default). Handlers may do bounded work. |
| **edge-triggered** | epoll reports only when readiness changes; the handler must drain until `EAGAIN` or it stalls. Not used here. |
| **EPOLLIN / EPOLLOUT** | Readable / writable readiness. `EPOLLOUT` is almost always ready, so arm it only when you have data or a connect pending. |
| **EPOLLERR / EPOLLRDHUP** | Error condition / peer half-closed. `EPOLLERR` should be handled before normal reads. |
| **SO_ERROR** | Socket-level error retrieved with `getsockopt` after an async `connect` completes. `0` means success. |
| **keep-alive** | Reusing one TCP connection for multiple HTTP requests. `wrk` and the dummy backend use it. |

## C++ and concurrency

| Term | Meaning |
|---|---|
| **RAII** | Resource Acquisition Is Initialization: a resource is owned by an object; its destructor releases it. `std::lock_guard`, `std::unique_ptr`, `std::shared_ptr` are RAII. |
| **mutex** | Mutual exclusion lock. One thread at a time enters the protected section. |
| **lock_guard** | RAII wrapper that locks on construction and unlocks on scope exit; no manual `unlock()`. |
| **atomic** | Type whose reads/writes are indivisible; no torn values or data races for that object. |
| **fetch_add** | Atomic read-modify-write: returns the value **before** the increment. Used by round robin. |
| **memory order** | Rules for visibility/ordering of atomic operations. Default `seq_cst` is the safest and what this code uses implicitly. |
| **data race** | Two threads access the same non-atomic object, at least one writes, without synchronization. Undefined behavior. |
| **shared_ptr** | Reference-counted owning pointer; the object is destroyed when the last owner drops it. Used by `ConnectionTracker`. |
| **unique_ptr** | Single-owner pointer; move-only. Used for lazily allocated `Buffer`s. |
| **move semantics** | Transfer ownership instead of copying. `Backend` is movable but not copyable because it holds atomics/mutex. |
| **deleted copy constructor** | `Backend(const Backend&) = delete;` prevents accidental copying of non-copyable members. |
| **lambda capture** | `[this, client_fd, client_ip]` copies those values into the thread's callable. Capturing by reference would dangle. |
| **join** | Block the caller until the target thread finishes, then reclaim it. |
| **detach** | Let the thread run independently; its resources are reclaimed on exit. Lifetime of referenced objects is now your problem. |
| **std::terminate** | Called if a joinable `std::thread` is destroyed without join/detach. Program aborts. |
| **std::system_error** | Exception thrown by `std::thread` creation and some library calls; caught around thread spawns here. |

## Load balancing

| Term | Meaning |
|---|---|
| **L4 load balancing** | Route by IP/port/protocol; forward the TCP stream without parsing it. Cheaper, protocol-agnostic, less semantic control. This project. |
| **L7 load balancing** | Parse the application protocol (HTTP) and route by path/header/cookie. More control, more CPU. Not implemented here. |
| **round robin** | Cycle through backends in order. Simple, ignores current load. |
| **least connections** | Pick the backend with the fewest active connections. Adapts to slow backends, but the count is a snapshot. |
| **consistent hashing** | Map clients and backends onto a ring; a client goes to the next backend clockwise. Adding/removing a backend remaps only a fraction of clients. |
| **virtual nodes** | Many ring points per backend (here 100) to smooth ownership ranges. |
| **hash ring** | Sorted map of hash -> backend. `lower_bound` finds the next point clockwise. |
| **session affinity** | Keeping a client on the same backend, often for local state or caches. Consistent hashing is one way. |
| **active health check** | A background thread periodically probes backends (here, a TCP connect). |
| **passive failover** | Detect failure during a real request/connect and try another backend. Here: initial connect only. |
| **failover** | Switching to a healthy backend when the chosen one fails. |
| **backend pool** | The configured list of `Backend` objects shared by all workers. |
| **backend_selections** | Count of routing decisions per backend. Incremented before connect; not a request count. |
| **active_connections** | Gauge of established proxied sessions per backend. Incremented after connect, decremented on cleanup. |
| **power of two choices** | Pick two random backends and take the less loaded one; a cheap improvement over pure random. Not implemented here. |

## Benchmarking

| Term | Meaning |
|---|---|
| **throughput / RPS** | Requests (or connections) completed per second. Says nothing about tail latency. |
| **latency** | Time per request/response. Report percentiles, not just the mean. |
| **percentile (P50/P99)** | P99 = 99% of observations are at or below this value. Tail latency matters for user experience. |
| **tail latency** | The slow end of the distribution (P95/P99/P99.9). Sensitive to queuing and scheduling. |
| **warmup** | Traffic before measurement to populate caches, JIT, connection pools, and steady state. |
| **repetition** | Re-running a cell to estimate variance. One run cannot give a confidence interval. |
| **confidence interval** | A range likely to contain the true mean; needs multiple samples. |
| **CPU pinning** | `taskset`/`cpuset` restricts a process to specific CPUs to reduce noise and make comparisons reproducible. |
| **context switch** | Saving one thread and resuming another. Voluntary = it blocked; nonvoluntary = it was preempted. High rates cost CPU. |
| **RSS** | Resident Set Size: physical pages currently resident for the process. |
| **PSS** | Proportional Set Size: shared pages divided among sharers. Better for per-process attribution than RSS. |
| **VmSize** | Virtual address space, including reserved-but-untouched thread stacks. Not RAM usage. |
| **control group** | A baseline that bypasses the system under test (here: direct-to-backend) to isolate proxy cost. |
| **Little's law** | `L = λ × W`: concurrency = arrival rate × time in system. Useful sanity check for throughput/latency. |
| **coordinated omission** | A benchmark flaw where a slow response delays the next request, hiding the true latency. Relevant when interpreting closed-loop load generators. |
| **threat to validity** | A reason the measurement may not generalize (loopback, small backend, Debug build, one host, one repetition). |
