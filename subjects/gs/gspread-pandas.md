# gspread-pandas

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Paradigmllc/gspread-pandas, licensed BSD-3-Clause, written in Python.

Evidence and recordings: https://argusic.com/subject/gspread-pandas

## Pinned environment

- Project commit: `bc6b412547365139afa2075f587fd5cf6bc400d1`
- Test commit: `bc6b412547365139afa2075f587fd5cf6bc400d1`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 1.3 to 1.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1 | 1.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/963817af-f231-4c4a-aaf1-196ee4475c6c) |
| 2 | pass with mocks | 92 | 1.5 | 1.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/23b9cf41-3592-4814-b7a4-4eb357d68cb6) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
