# kev

**Verdict: runs.** Argusic Score 94 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/jaredpalmer/kev, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/kev

## Pinned environment

- Project commit: `3e1cd3bb588a388a06827443380befece23e68c7`
- Test commit: `3e1cd3bb588a388a06827443380befece23e68c7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 30.8 to 62.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 1.5 | 62.6 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/42c80365-1525-462d-b423-cec8131305fa) |
| 2 | pass | 100 | 5 | 34.2 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/8d1d5cd9-05e0-4f47-b19d-c52379720e2a) |
| 3 | pass | 90 | 1 | 30.8 | 4 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/8f57e195-b2bb-4452-a0ae-d40ad7f3c4d8) |

## What was observed on a clean machine

Attempt 1:

- `test_api.py: all 10 tests fail , require running kev.serve`
- 2 min: `test_model.py: OOM-killed (8GB cgroup limit) or skipped`
- 3 min: `test_unit.py: 8 full_weight/interpolation tests hang on CPU (train tiny models, exceed 8GB limit)`
- 5 min: `Smoke training OOMs on CPU under 8GB cgroup limit`

Attempt 2:

- 1 min: `uv not on PATH`
- `FastAPI not installed (optional dependency)`
- `Training OOM on CPU (exit 137)`

Attempt 3:

- 1 min: `uv not pre-installed`
- 1 min: `tests/test_unit.py failed without --extra serve (ModuleNotFoundError: fastapi)`
- `test_model.py OOM killed on CPU (needs GPU or more memory)`
- `kev.train --n_per_source 40 OOM killed on CPU`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
