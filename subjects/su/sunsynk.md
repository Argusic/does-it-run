# sunsynk

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/kellerza/sunsynk, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/sunsynk

## Pinned environment

- Project commit: `4628ca7e7431667cc47bef4e12babf4c2e732291`
- Test commit: `4628ca7e7431667cc47bef4e12babf4c2e732291`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 1.1 to 2.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 7 | 2.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/52d915fb-3303-4fae-9313-4f5b4446cad4) |
| 2 | pass | 100 | 0.5 | 1.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/084e3644-008d-4059-820e-b9dd1e44a012) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `ModuleNotFoundError: No module named 'pysolarmanv5' - two test modules import sunsynk.solarman, whose dependency exists only in the optional 'solarman' extra, which 'uv sync' (default + dev groups) did not install`

Attempt 2:

- 0.1 min: `Missing optional dependency pysolarmanv5 caused 2 test collection errors`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
