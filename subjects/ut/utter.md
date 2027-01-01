# Utter

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/AIpRoBuilder/Utter, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/utter

## Pinned environment

- Project commit: `2aa6ecce14950e499590c282402b5eeb2320f959`
- Test commit: `2aa6ecce14950e499590c282402b5eeb2320f959`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 7.2 to 13.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 13 | 13.1 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/02e829a7-d73a-44ed-bb4d-75e48f03c8a5) |
| 2 | pass with mocks | 92 | 7 | 7.2 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/8c078c4e-7868-41f6-9d5f-7fe2318f78ba) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `pip install failed: externally-managed-environment`
- 1 min: `pip install failed: ag-ui-workflow git tag v0.2.0 not found`
- 5 min: `pip install failed: pydaograph build requires Python.h (C extension)`
- 1 min: `pydaograph build: pyconfig.h includes x86_64-linux-gnu/python3.12/pyconfig.h not found`
- 2 min: `Generated service exits with ModuleNotFoundError: No module named 'dotenv'`

Attempt 2:

- 2 min: `Git tag v0.2.0 does not exist for dependency ag-ui-workflow (only v1.0.0 and master)`
- 3 min: `pydaograph C++ extension requires CPython dev headers (Python.h) which are not installed and apt is unavailable (no root)`
- 1 min: `229 of 278 tests pass; 49 tests fail because mock pydaograph cannot run the native DAG pipeline (no actual C++ runtime)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
