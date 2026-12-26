# req

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/imroc/req, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/run/46b2135f-8d98-4ae2-9508-287212d38daa

## Pinned environment

- Project commit: `2affd4787737e8315ff3ffd61a3388eda32d0755`
- Test commit: `2affd4787737e8315ff3ffd61a3388eda32d0755`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 1.9 to 4.9 minutes
- Methodology: version 1.7, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 4.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/46b2135f-8d98-4ae2-9508-287212d38daa) |
| 2 | pass | 100 | 1.5 | 1.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/a63583ac-1a27-4bdf-bfd1-e180db9294a1) |
| 3 | pass | 100 | 1.5 | 1.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/7bb022e2-b247-4bfa-8655-b886e63a9fa5) |

## What was observed on a clean machine

Attempt 3:

- 0.5 min: `Go compiler not installed in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
