# cortexdb

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/liliang-cn/cortexdb, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/cortexdb

## Pinned environment

- Project commit: `42e70daa12d8e59adafa4be4e92a02be41ec85aa`
- Test commit: `42e70daa12d8e59adafa4be4e92a02be41ec85aa`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 6.2 to 14.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 4 | 14.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/4d792a3a-d333-4a33-922c-86c922cb2997) |
| 2 | pass | 100 | 6 | 6.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/e7e5e5ea-8303-42a3-90f7-6f5ebe2d2e65) |

## What was observed on a clean machine

Attempt 2:

- 3 min: `Go 1.25.0 was not installed in the container (no root access, no apt install)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
