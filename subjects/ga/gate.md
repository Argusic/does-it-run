# gate

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/minekube/gate, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/gate

## Pinned environment

- Project commit: `7d9b2e1debcb4edde33f6ea0032aef91991b3b9b`
- Test commit: `7d9b2e1debcb4edde33f6ea0032aef91991b3b9b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 3.8 to 4.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 12 | 4.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/0a93bb98-9442-4ca5-954d-d8d5f9baee71) |
| 2 | pass | 100 | 25 | 3.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/38d18c17-94ea-4686-874a-088ada570160) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
