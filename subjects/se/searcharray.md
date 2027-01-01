# searcharray

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/softwaredoug/searcharray, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/searcharray

## Pinned environment

- Project commit: `5ead0c721128d506264be33d9445e9a8508c5f98`
- Test commit: `5ead0c721128d506264be33d9445e9a8508c5f98`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 30.4 to 35 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 35 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/c4c13d20-0a24-453e-ba1d-306ea9c9caa8) |
| 2 | pass | 100 | 30 | 30.4 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/cb3c81ba-f169-4622-bc65-40267b81e09c) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `sortednp fails to build from source - needs Python.h (python3-dev)`
- 5 min: `libpython3.12-dev not installed - Cython extensions cannot find Python.h or pyconfig.h`

Attempt 2:

- 3 min: `sortednp failed to build from source (missing python3-dev/Python.h)`
- 5 min: `Cython extensions failed to compile: missing Python.h (python3-dev not installed, no root)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
