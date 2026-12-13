# agents

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/scarletkc/agents, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/run/28618f01-d398-46d3-be62-31efb3c8080e

## Pinned environment

- Project commit: `eb55005652d5708f369bde008cc48c71159f9e95`
- Test commit: `eb55005652d5708f369bde008cc48c71159f9e95`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 1.9 to 2.1 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 1 | 1.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/28618f01-d398-46d3-be62-31efb3c8080e) |
| 2 | pass | 100 | 0 | 2.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/e0a8200c-a3c1-4941-8b47-3cbf681b89eb) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
