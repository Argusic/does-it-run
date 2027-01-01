# basalt

**Verdict: runs with mocks.** Argusic Score 39.6 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/jesdga95/basalt, licensed MIT, written in C++.

Evidence and recordings: https://argusic.com/subject/basalt

## Pinned environment

- Project commit: `a48a775545bdcb2772f866669ea5b3cc3f93a512`
- Test commit: `a48a775545bdcb2772f866669ea5b3cc3f93a512`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 3; wall time 24.2 to 45 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | 2 | 24.2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/126842e9-2f48-44c5-a3b3-0ecae8805599) |
| 2 | pass with mocks | 92 | 44 | 45 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/19ca4881-f9c3-4650-8462-8ac52feb0541) |
| 3 | fail | 6.67 | 2 | 33.9 | 3 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/75cd2641-ba00-4bcb-b5d3-f42beb504d66) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `CUDA toolkit (nvcc) not installed - cannot compile C++/CUDA engine; no root to install nvidia-cuda-toolkit`
- `6 server tests fail flakily in parallel/timing-dependent tests (test_parallel, test_concurrency, test_restart_waiters)`

Attempt 2:

- 1 min: `pip install failed: externally managed environment`
- 1 min: `ninja not found (needed for cmake -G Ninja)`
- `CUDA toolkit not found: no nvcc, no GPU (no Blackwell GPU in container)`
- `test_image_sources.py hangs due to network fetch tests`

Attempt 3:

- `CUDA 13 toolkit not found`
- `Ninja not found (installed via pip)`
- `test_image_sources.py, test_parallel.py, test_tool_result_images.py, test_concurrency.py hang (likely need real engine binary)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
