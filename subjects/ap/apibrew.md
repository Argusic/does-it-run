# apibrew

**Verdict: runs with mocks.** Argusic Score 71 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/tislib/apibrew, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/apibrew

## Pinned environment

- Project commit: `d3fd46fcfb64329c8ceef65aeae33b56d4d2fd80`
- Test commit: `d3fd46fcfb64329c8ceef65aeae33b56d4d2fd80`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 2; wall time 6.9 to 24.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 9 | 24.2 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/92b28caf-9742-453a-92b3-3478a0dcc5c9) |
| 2 | fail | 50 | 7 | 6.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/956e67ee-f3b5-48ef-bf39-48c986ae3fe3) |

## What was observed on a clean machine

Attempt 1:

- 1.3 min: `No Go or PostgreSQL in container`
- 3 min: `modules/modules.go corrupt - malformed generated code`
- 30 min: `Test suite hangs during init - async handlers block on nil ctx.Done()`
- 10 min: `Server hangs on clean DB init - same root cause plus nano module deadlock`

Attempt 2:

- 2 min: `modules/modules.go had corrupted codegen output with conflicting package declarations (package module vs modules)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
