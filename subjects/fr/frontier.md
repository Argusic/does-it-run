# frontier

**Verdict: runs.** Argusic Score 90 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/singchia/frontier, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/frontier

## Pinned environment

- Project commit: `dda09a10387750fba85aab0853439081715ffcc6`
- Test commit: `dda09a10387750fba85aab0853439081715ffcc6`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 23.1 to 27.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 80 | 3.5 | 27.8 | 3 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/1ad156ac-8b93-45a5-891f-d8d1ea0a009d) |
| 2 | pass | 100 | 20 | 23.1 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/1b746791-8bcd-46bd-85ae-228c36778f5e) |

## What was observed on a clean machine

Attempt 1:

- 10 min: `TestListenUDP hangs waiting for UDP packet (listen_test.go:19)`
- `TestEdgeManagerStream crashes with nil pointer dereference (edge_dataplane_test.go:34)`
- `TestServiceManager crashes with nil pointer dereference (service_manager_test.go:37)`

Attempt 2:

- 3 min: `edge_manager.go called exchange.AddEdgebound(em) without nil check , segfault when exchange is nil in test`
- 2 min: `service_manager.go called exchange.AddServicebound(sm) without nil check , segfault when exchange is nil in test`
- 1 min: `service_manager_test.go used same port 1202 as edgebound test , bind conflict`
- 2 min: `listen_test.go TestListenUDP used port 8080 (conflict) and blocked forever on Accept with no sender`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
