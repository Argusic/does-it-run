# 4chan-downloader

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Exceen/4chan-downloader, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/4chan-downloader

## Pinned environment

- Project commit: `6a85cb03fd3ce106b3250bc1437b75d9d1d61a01`
- Test commit: `6a85cb03fd3ce106b3250bc1437b75d9d1d61a01`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3.5 to 6.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.1 | 3.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/0cd0fc7f-6fb4-4684-ae9f-8b6532dab525) |
| 2 | pass | 100 | 7 | 6.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/15ce9e93-9eaf-4638-bdd3-c02cc1d9fb80) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `pip install failed due to externally-managed-environment (PEP 668)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
