# Octop

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/TencentCloud/Octop, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/octop

## Pinned environment

- Project commit: `e473dd3c4a4741618ffde1a42a3492341a189e8e`
- Test commit: `e473dd3c4a4741618ffde1a42a3492341a189e8e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 15.9 to 45.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 37 | 44.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/ef3b9dc0-13a5-487e-a0b2-e2228ba66aa9) |
| 2 | pass | 100 | 12 | 15.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/c9210ef6-004f-47da-811e-ffffb95b6012) |
| 3 | pass | 100 | 46 | 45.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/ecb53e4d-f573-408f-b8ca-899949677a6d) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `uv package manager not found in PATH`
- 8 min: `evdev build failure: Python.h missing (no python3-dev, no root)`

Attempt 2:

- 5 min: `python3-dev package not installed , missing Python.h and cpython/* headers needed to compile evdev (dependency of pynput→octop-harness[all])`

Attempt 3:

- 5 min: `evdev C extension fails to compile - python3-dev not available in container (no root). evdev is pulled by pynput from octop-harness[all] desktop extra.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
