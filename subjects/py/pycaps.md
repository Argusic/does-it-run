# pycaps

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/francozanardi/pycaps, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/pycaps

## Pinned environment

- Project commit: `68a6843bbd3f7d0ea33047ffb1045d978a7671c4`
- Test commit: `68a6843bbd3f7d0ea33047ffb1045d978a7671c4`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3.2 to 8.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 3.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/3c27d549-7204-4b56-97dd-6831f72239f3) |
| 2 | pass | 100 | 12 | 8.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/fa34377d-7046-4024-b380-1e34853fb223) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Post-install render with default CSS renderer failed: Playwright Chromium browser not installed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
