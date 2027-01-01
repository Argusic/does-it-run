# connectonion

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/openonion/connectonion, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/connectonion

## Pinned environment

- Project commit: `9aafeef84bb63424ae2fd85c0a45c61706f372c1`
- Test commit: `9aafeef84bb63424ae2fd85c0a45c61706f372c1`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, run with mocked services
- Valid runs: 2; wall time 37.2 to 87 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | timeout | none | n/a | 87 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/c4c04b3b-81af-4877-9fd0-c37c1676067d) |
| 2 | pass with mocks | 92 | 2 | 37.2 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/ce833d55-fd2c-4049-929f-1a32fe21066f) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `Externally managed Python environment (PEP 668)`
- 1 min: `Missing pytest-timeout and psutil for test suite`
- 1 min: `test_admin_logs_reads_the_log... needs OPENONION_API_KEY env var`
- `Browser e2e tests need patchright install chromium (browser binary ~300MB)`
- `test_cli_help_contract.py hangs (runs co audit with many subprocesses)`
- `REM tests need playwright library`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
