# agentic-os

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/KbWen/agentic-os, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/agentic-os

## Pinned environment

- Project commit: `a33cc1145901db0e063f670c33cccca945caf913`
- Test commit: `a33cc1145901db0e063f670c33cccca945caf913`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 9.3 to 13.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 4 | 9.3 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/2a9cf5df-6210-4ca1-b0bb-2e4d5f6c9032) |
| 2 | pass | 100 | 5 | 13.7 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/820ca450-2b7e-4024-a247-71c4b8b50de5) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `python command not found , only python3 available`
- 1 min: `pytest not installed for system python3`

Attempt 2:

- 4 min: `python command not found (only python3 exists); symlink to venv failed due to symlink resolution changing sys.path`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
