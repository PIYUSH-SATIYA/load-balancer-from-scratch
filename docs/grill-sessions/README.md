# Grill Sessions — 10-hour mastery track

Durable log for a time-boxed study of this TCP load balancer. **Total budget: ~10 hours.**
Docs only: these sessions do not modify source code; labs use the existing `build-host/` binaries.

## Finish line

After ~10 hours the learner should be able to, without notes:

1. Draw the client -> proxy -> backend data path and name every syscall.
2. Explain thread-per-connection vs `epoll`, and where each succeeds or fails.
3. Defend round-robin vs least-connections vs consistent hashing, including failure modes.
4. Explain active vs passive failover and why retrying an established TCP stream is unsound.
5. Interpret RPS, P50/P99, RSS/PSS/VmSize, and context switches, and name one threat to validity.
6. Give a 3-minute project pitch and answer 12-15 interview questions.

## Tiering

| Tier | Topics | Depth |
| --- | --- | --- |
| 1 — master | data path, sockets/TCP, thread-per-connection, epoll state machine, routing, health/failover, benchmark literacy | explain + lab + quiz |
| 2 — read once | config/getopt, `SIGUSR1` stats, CMake, Docker | walkthrough only |
| 3 — skip | standalone rebuild, edge-triggered epoll, TLS/L7, kernel bypass, production hardening | known unknowns |

## Schedule (4 sessions x 2.5 h)

| Session | Content | Status |
| --- | --- | --- |
| S1 | Orientation, sockets/TCP, thread-per-connection relay | in progress |
| S2 | Concurrency & C++ ownership, routing algorithms, health/failover | pending |
| S3 | `epoll` event loop deep dive | pending |
| S4 | Multi-worker scaling, benchmark literacy, interview pack, final assessment | pending |

## Ground rules

- Teaching style: explain -> lab -> quiz (mixed, not pure Socratic).
- Say "just tell me" to override questioning for the current point.
- Skill levels are 0-5 and are earned by demonstrated answers, not attendance.
- Labs never edit `src/`; they run binaries and inspect the OS.

## Progress

| Session | Date | Topic | Skill map |
| --- | --- | --- | --- |
| S1 | 2026-12-01 | orientation + sockets/TCP + threaded relay | pending diagnostic |
| S2 | — | — | — |
| S3 | — | — | — |
| S4 | — | — | — |
