# runpool

**Verdict: runs with mocks.** Argusic Score 86 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/rhobuild/runpool, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/runpool

## Pinned environment

- Project commit: `5d33dc4b9bca681cc869b66edbc77559e230daa3`
- Test commit: `5d33dc4b9bca681cc869b66edbc77559e230daa3`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 2; wall time 3.1 to 3.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 5 | 3.2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/815d11fb-f714-426e-bd62-36ccb4528a53) |
| 2 | fail | 80 | 4 | 3.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/666b93e7-d1ad-4f3e-871a-a125cfa35807) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Go not installed in environment`
- `Docker Engine 28+ not available (no root access)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
