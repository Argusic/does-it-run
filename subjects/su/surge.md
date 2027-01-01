# Surge

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/SurgeDM/Surge, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/surge

## Pinned environment

- Project commit: `01e4ed6eeb11f52eeb96b8ab319b242d51841cd0`
- Test commit: `01e4ed6eeb11f52eeb96b8ab319b242d51841cd0`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 2 to 20.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 7 | 20.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/9459cc84-2e3b-410a-b5e0-f7721908ad78) |
| 2 | pass | 100 | 1.5 | 4.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/96782805-3d4d-4351-b712-01fa502f7679) |
| 3 | pass | 100 | 3.3 | 2 | 0 | 0 | standard | reviewed on 2026-12-29 | [run](https://argusic.com/run/50641c27-53a7-416c-a20f-c9dcf72e2cb4) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
