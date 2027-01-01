# IntuneCD

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/almenscorner/IntuneCD, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/intunecd

## Pinned environment

- Project commit: `2c5b2f787e01d496a130c24960a9ef911d516069`
- Test commit: `2c5b2f787e01d496a130c24960a9ef911d516069`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 1.1 to 1.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.25 | 1.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/5bea66df-63bf-458e-bd70-8b4ef9772e40) |
| 2 | pass with mocks | 92 | 0.8 | 1.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/12ad2b08-a65f-40c7-9d8f-d183ec6618ea) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
