# Session 01 addendum — diagnostic answers & the epoll lifetime model

**Date:** 2026-12-03
**Companion to:** `session-01.md` in this directory (orientation, sockets/TCP, threaded relay)
**Scope:** docs only. No source changes.

This file resolves the four diagnostic questions left as `(pending)` in `session-01.md`,
and records the one concept that took the longest to land: why `EpollCore` stores
per-connection state in a heap `Session`, while `ProxyCore` can keep it on a thread stack.

Grades are provisional (0–5) and are earned by demonstrated answers, not attendance.

## Scorecard

| # | Question | Learner answer | Grade | Verdict |
|---|---|---|---|---|
| 1 | `join()` vs `detach()` | join blocks; detach separates | 2/5 | Right idea, imprecise lifetime model |
| 2 | Nonblocking `recv()` with no data | guessed `EINPROGRESS` | 1/5 | Wrong constant; right instinct about `errno` |
| 3 | LB purpose + L4 vs L7 | utilization + "kernel vs app control" | 2/5 | LB purpose OK; L4/L7 axis reversed |
| 4 | First curl and RR index | first real connection gets index 0; a prior connection shifts the rest | 3/5 | Correct prediction; probe detail missing |

## Q1 — `join()` vs `detach()`

**What was said:** `join()` makes the parent wait for the child before terminating; `detach()`
fully separates them, and whichever finishes first terminates.

**Corrections:**

- `join()` blocks the **caller at the `join()` call** until the target thread finishes. The
  caller then continues. It is not about the caller "terminating."
- `detach()` does **not** make one thread terminate the other. It severs the association. The
  thread runs independently and its resources are reclaimed when it exits.
- The real danger of `detach()` is **lifetime**: the detached thread can outlive the objects it
  references (`this`, references, raw pointers). You also lose the ability to wait for it.
- Interview-grade detail: destroying a `std::thread` that is still **joinable** (neither joined
  nor detached) calls `std::terminate()`. Always join or detach.

**Where this code uses both:** `main.cpp` joins the epoll worker threads; `ProxyCore` detaches
the per-connection relay threads. The detached relay threads are safe only because shared state
is kept alive by `std::shared_ptr<ConnectionTracker>` and the `Backend` pool outlives them.

## Q2 — Nonblocking `recv()` with no data

**What was said:** probably `EINPROGRESS`.

**Correct answer:** `recv()` returns `-1` and sets `errno` to `EAGAIN` (or `EWOULDBLOCK`; the
same value on Linux).

- `EINPROGRESS` is what a nonblocking **`connect()`** returns when the handshake is still in
  progress (see `ProxyCore`'s upstream connect and `EpollCore`'s async connect).
- `errno` is a **thread-local `int`**. `EAGAIN` is a macro constant, usually an integer literal.
- Why this enables one thread for many sockets: the loop does not call `recv()` blindly.
  `epoll_wait` reports which fds are readable; the handler reads until `EAGAIN`, then returns to
  serve the next ready fd. No thread ever blocks on an empty socket.

```cpp
// The shape of every nonblocking read in epoll_core.cpp
ssize_t n = recv(fd, buf, space, 0);
if (n > 0)          { /* consume bytes */ }
else if (n == 0)    { /* peer sent FIN */ }
else if (errno == EAGAIN || errno == EWOULDBLOCK) { /* nothing now; come back later */ }
else                { /* real error */ }
```

## Q3 — Load balancing and L4 vs L7

**What was said:** distributes load so some servers are not overloaded; L4 controls "from kernel
fds to TCP packets," L7 "just application level."

**LB purpose, completed:** distribute connections/requests across a pool to improve
**utilization**, **latency**, and **availability**; remove failed nodes via health checks; allow
horizontal scaling; optionally keep a client on the same backend (session affinity).

**L4 vs L7, corrected:** the axis is *semantic depth vs cost*, not "kernel vs application."

| | L4 | L7 |
|---|---|---|
| Decides from | IP, port, protocol, TCP connection | parsed HTTP request: path, headers, cookies |
| Payload | opaque byte stream | parsed and possibly rewritten |
| Routing unit | connection | request |
| Cost | lower | higher |
| TLS | passthrough | can terminate |
| Retry | connection only | per request possible |
| This repo | `ProxyCore` / `EpollCore` | **not implemented** |

L4 has **less** semantic control, not "the finest control." L7 has **more** semantic control and
costs more CPU. This project is deliberately L4: it never parses HTTP.

## Q4 — Round-robin shift and the readiness probe

**What was said:** with an empty start, the first real curl gets backend 0; an earlier held
connection shifts subsequent requests.

**Correct in substance.** Two precision fixes:

- The earlier connection in `session-01.md` was the `/dev/tcp/.../18080` **readiness probe**. It
  is a real proxied TCP connection, so it consumed round-robin index 0. It was not "held"; it
  completed and closed, but the counter had already advanced.
- A connection consumes **one** round-robin slot at `select_backend` time. Holding it open does
  not keep consuming slots.
- The **health checker does not consume RR slots**: `HealthChecker` connects directly to each
  backend and never calls `select_backend`.
- Real quirk: if a backend is `DOWN`, `RoundRobin` calls `counter.fetch_add(1)` again for the
  next candidate, so one connection can advance the counter multiple times.
- Verify with `SIGUSR1`: `backend_selections` reports exactly how many selections each backend
  received.

## The big one — stack state vs heap `Session`

**One sentence:** in `ProxyCore`, the dedicated thread *is* the connection's memory; in
`EpollCore`, the handler returns after every event, so the connection's memory must live in a
heap object that outlives the call.

### Why bytes need a home at all

`recv()` **removes** bytes from the kernel's receive buffer and copies them into your process.
After `recv()` returns 10, the kernel no longer owns those 10 bytes. Your process owns them. If
you do not store them, they are lost.

### Threaded timeline

```text
thread dedicated to connection #7:
  recv() -> 10 bytes into local char buffer[8192]
  send() -> EAGAIN (backend send buffer full)
  [ thread parked INSIDE relay_traffic; stack alive ]
  ... 500 ms ...
  send() retried -> succeeds
```

The thread never returns until the connection ends, so the stack frame is the storage.

### Epoll timeline

```text
ONE thread, 10,000 connections:
  handle_client_read(#7):
      recv() -> 10 bytes
      send() -> EAGAIN
      return              <-- stack frame destroyed
  handle_client_read(#8): ...
  handle_backend_read(#9): ...
  epoll_wait()            <-- sleep
  ... 500 ms ...
  epoll_wait(): "#7 backend is writable"
  handle_backend_write(#7):
      needs the 10 bytes -> must find them in Session
```

The single thread cannot stay parked inside `handle_client_read(#7)`; if it did, the other 9,999
connections would starve. Returning destroys locals. So the bytes live in
`Session::c2b_buffer` (heap, owned by `std::unique_ptr<Buffer>`) and are found again through the
`sessions` map keyed by fd.

### Code map

`src/epoll_core/epoll_core.h`:

```cpp
struct Buffer {
    char data[16384];
    int head = 0;   // first unsent byte
    int tail = 0;   // one past last written byte
    bool empty() const { return head == tail; }
    int length() const { return tail - head; }
    int space() const { return sizeof(data) - tail; }
    void consume(int n) { head += n; if (head == tail) head = tail = 0; }
    // compact() memmoves [head, tail) to the front when space runs out
};

struct Session {
    int client_fd = -1;
    int backend_fd = -1;
    Backend* backend_node = nullptr;
    std::unique_ptr<Buffer> c2b_buffer;  // client -> backend
    std::unique_ptr<Buffer> b2c_buffer;  // backend -> client
    ...
};
```

`src/epoll_core/epoll_core.cpp:126` (`handle_client_read`) stores new bytes at
`data + tail`, advances `tail`, and tries an immediate `send`. If `send` returns `EAGAIN`, the
bytes stay in `data[head..tail)`. `update_session_epoll` then arms `EPOLLOUT` on the backend fd
because `c2b_buffer` is non-empty. `handle_backend_write` (`:220`) retries the same slice later.

### Dry run and answer

Start: `head = 0`, `tail = 10240`, so `length() = 10240`. `send()` returns `4096`.

1. `consume(4096)` -> `head = 4096`, `tail = 10240`, `length() = 6144`.
2. Not empty, so the buffer is **kept** (no `reset()`).
3. `update_session_epoll` arms **`EPOLLOUT`** on the backend fd, because
   `c2b_buffer && !c2b_buffer->empty()`.

One wording fix from the learner's answer: the **thread does not terminate** when the handler
returns; the thread stays alive and goes back to `epoll_wait`. And the lost bytes would be the
ones **already read but not yet sent**, not future bytes.

## Skill map after this session

```text
Topic: this codebase                          overall: ███░░░░░░░ 25%
---------------------------------------------------------------------
Threading & ownership       [████░░░░░░] 2/5  can follow along
LB concepts (L4/L7)         [████░░░░░░] 2/5  can follow along
Sockets & TCP lifecycle     [██░░░░░░░░] 1/5  heard of it
Concurrency primitives      [██░░░░░░░░] 1/5  heard of it
Routing algorithms          [██░░░░░░░░] 1/5  heard of it
Health checks & failover    [██░░░░░░░░] 1/5  heard of it
epoll / nonblocking I/O     [██░░░░░░░░] 1/5  heard of it (lifetime idea now follows)
Benchmark literacy          [██░░░░░░░░] 1/5  heard of it
---------------------------------------------------------------------
```

## Next

Finish S1: TCP state transitions (`LISTEN`, `ESTABLISHED`, `CLOSE_WAIT`, `TIME_WAIT`), FIN vs
RST, and the partial-send / half-close drill. Then S2.
