# exo

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/exo-explore/exo, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/exo

## Pinned environment

- Project commit: `21a54c5ea0230a3bec1e1a786d200126c7e34ec6`
- Test commit: `21a54c5ea0230a3bec1e1a786d200126c7e34ec6`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 8.2 to 26.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 92 | 10 | 15.6 | 5 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/bea1a92c-b857-44a4-bbd8-756185dbd0e7) |
| 2 | pass | 100 | 20 | 26.3 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/ab5faa29-2442-4eeb-b293-98e862a84668) |
| 3 | pass | 100 | 6 | 8.2 | 7 | 7 | standard | not yet reviewed | [run](https://argusic.com/run/60f3f109-1edc-44a9-911e-90d8654194d4) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `uv binary not found in environment`
- 1 min: `Python 3.13 not available (system has 3.12)`
- 1 min: `exo_tools workspace package not installed by uv sync`
- `mlx.core CUDA prebuilt wheel has undefined symbol on CPU-only Linux container`
- `5 test collection errors in mlx/worker tests due to missing GPU accelerator`

Attempt 2:

- 1 min: `uv not installed`
- 5 min: `Rust toolchain not installed`
- 1 min: `exo_tools module not found in test conftest`
- 1 min: `Rust test had stale method signature (missing discovery_service_port arg)`

Attempt 3:

- 1 min: `Python 3.12 system-installed, project requires 3.13`
- 1 min: `uv not found in PATH`
- 1 min: `Rust not installed (needed for exo-rs Rust bindings)`
- `System package install blocked by externally-managed-environment`
- `Root tests/conftest.py requires exo_tools module not in the repo`
- `Worker tests require mlx optional dependency not installed by default`
- `HF_TOKEN not set, HuggingFace models require auth`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
