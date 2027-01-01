# Edge0

**Verdict: runs with mocks.** Argusic Score 78 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Edge0-AI/Edge0, licensed Apache-2.0, written in C++.

Evidence and recordings: https://argusic.com/subject/edge0

## Pinned environment

- Project commit: `9a56e4da063bebff79152165891f84663814933f`
- Test commit: `9a56e4da063bebff79152165891f84663814933f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 3; wall time 9.3 to 26.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 5 | 26.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/044bef79-cb45-4a63-834f-7de10b767fa4) |
| 2 | pass with mocks | 92 | 200 | 9.3 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/54285012-b10b-4bad-90c6-4fd522b8d79c) |
| 3 | fail | 50 | 5 | 10.5 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/47f098be-8867-47bd-b9d2-a68d56825c9a) |

## What was observed on a clean machine

Attempt 1:

- 20 min: `MLX (Apple Silicon) wheel installs on x86_64 Linux but libmlx.so is missing , all MLX code fails at import`

Attempt 2:

- 10 min: `mlx PyPI wheel on Linux x86_64 provides no native shared library (libmlx.so)`
- 5 min: `mlx-cpu JIT compilation fails with GCC 13 on Ubuntu 24.04 (_Float128 redeclaration)`

Attempt 3:

- 12 min: `MLX native library libmlx.so not available on Linux x86_64; MLX is Apple Silicon only`
- 1 min: `System Python is externally managed (PEP 668)`
- 2 min: `transformers package fails on mock mlx due to missing __spec__`
- 3 min: `Dataclass field ordering error from mock BaseModelArgs having model_type as class attr`
- 3 min: `Multiple missing mlx/mlx_lm submodule attributes in mock`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
