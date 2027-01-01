# gracy

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/guilatrova/gracy, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/gracy

## Pinned environment

- Project commit: `44df30beb31733c71ffae6759fae230588143d21`
- Test commit: `44df30beb31733c71ffae6759fae230588143d21`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4.9 to 7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1 | 7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/58a4b24d-0f3e-4745-abf9-ac09b85c951b) |
| 2 | pass | 100 | 12 | 4.9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/637ac4c0-70e7-42d6-a2d4-4cfc4f0d1f9d) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `System Python blocked by PEP 668 externally-managed environment`

Attempt 2:

- 3 min: `pip install failed because the system Python is externally managed (PEP 668)`
- 2 min: `maturin develop failed because maturin 1.16 passed --group flag to pip which is unsupported`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
