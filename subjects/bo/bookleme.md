# bookleme

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/bookleme/bookleme, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/bookleme

## Pinned environment

- Project commit: `ed16e4b92b3d54fcdd23eb58789f961786e42b23`
- Test commit: `ed16e4b92b3d54fcdd23eb58789f961786e42b23`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 0.9 to 1.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0 | 1.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/52689cac-7566-4898-9acb-bc759942dbc5) |
| 2 | pass | 100 | 0.5 | 0.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/657ac13e-68b8-46c5-b6ef-b27ac8f3cf92) |

## What was observed on a clean machine

Attempt 2:

- 0.5 min: `pyproject.toml missing package discovery config , 'pip install -e .' failed with flat-layout error`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
