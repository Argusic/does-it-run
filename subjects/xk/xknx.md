# xknx

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/XKNX/xknx, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/xknx

## Pinned environment

- Project commit: `02994fae144077179a7c53cbd5cd6bc831ebf141`
- Test commit: `02994fae144077179a7c53cbd5cd6bc831ebf141`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.6 to 4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 4 | 4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/33ad16ad-fdff-45ad-a57d-a53e8751fc36) |
| 2 | pass | 100 | 0.02 | 2.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/86ec07b6-dece-40b6-8461-767fcce544a2) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `uv package manager not installed in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
