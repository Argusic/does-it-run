# agents

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/astronomer/agents, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/run/746045ff-1fda-472c-b68d-d7383c1e9137

## Pinned environment

- Project commit: `cbe1141f547bcf0506babb9778a7696bf15eff66`
- Test commit: `cbe1141f547bcf0506babb9778a7696bf15eff66`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 7.7 to 48.8 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 22 | 48.8 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/746045ff-1fda-472c-b68d-d7383c1e9137) |
| 2 | pass | 100 | 5 | 7.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/d4665d9d-641d-44f0-9ff4-92942cfe10b9) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `pip install uv blocked by PEP 668 (externally-managed-environment)`
- 8 min: `3 unit tests failed when plugin.py imported before test_server.py (plugin monkeypatched shared _manager auth getters at import time)`
- 10 min: `No Airflow instance available for integration tests`

Attempt 2:

- 3 min: `3 test_server.py tests (TestGetAuthToken) failing due to test pollution: plugin.py module-level code monkey-patches _manager._get_auth_token but the reset_config fixture didn't save/restore it`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
