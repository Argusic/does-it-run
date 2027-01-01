# iPhone-use

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/zhongerxin/iPhone-use, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/iphone-use

## Pinned environment

- Project commit: `5cc2fa8808187797d73aea2167104f370dc29724`
- Test commit: `5cc2fa8808187797d73aea2167104f370dc29724`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 3; wall time 6.4 to 8.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 6 | 6.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/cfc602b5-02fb-47fb-8fbd-032561613921) |
| 2 | pass with mocks | 92 | 0 | 7.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/c8fe9ea3-141f-4f07-a1f6-b8f751aea6c1) |
| 3 | pass with mocks | 92 | 2 | 8.5 | 10 | 10 | standard | not yet reviewed | [run](https://argusic.com/run/374e1ca5-287d-46e2-b326-1780e34e296c) |

## What was observed on a clean machine

Attempt 3:

- 1 min: `test_benchmark.py imports from sibling test_controller module not in path`
- `test_fallback.py imports from sibling test_controller module not in path`
- `test_latency.py imports from sibling test_controller module not in path`
- `test_observation_budget.py imports from sibling test_controller module not in path`
- `test_preview_recovery.py imports from sibling test_controller/test_screen modules not in path`
- `test_protocol.py imports from sibling test_controller module not in path`
- `test_recovery.py imports from sibling test_controller module not in path`
- `test_screen_protocol.py imports from sibling test_controller module not in path`
- `test_snapshot_limits.py imports from sibling test_controller module not in path`
- `test_snapshot_restore_runtime.py imports from sibling test_client module not in path`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
