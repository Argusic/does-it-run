# logdy-core

**Verdict: runs.** Argusic Score 65 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/logdyhq/logdy-core, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/logdy-core

## Pinned environment

- Project commit: `3d870d951f968d45fd5d4e373a2c98db0a2a8d8b`
- Test commit: `3d870d951f968d45fd5d4e373a2c98db0a2a8d8b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 2; wall time 6.9 to 24.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 7 | 6.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/f67f4377-ea6f-4eb0-b03f-e1e3080d8536) |
| 2 | fail | 30 | 0.1 | 24.9 | 1 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/43fa5e78-e82f-43cd-8c85-feb005134b90) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Go compiler not pre-installed in container (go binary not found on PATH)`

Attempt 2:

- 0.1 min: `selftest output missing`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
