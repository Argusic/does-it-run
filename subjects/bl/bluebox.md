# bluebox

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/VectorlyApp/bluebox, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/bluebox

## Pinned environment

- Project commit: `1021d39243f6e64d6441ff3891d0c868cea95fec`
- Test commit: `1021d39243f6e64d6441ff3891d0c868cea95fec`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 2.8 to 5.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 2.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/4e68f31b-999a-4847-9c53-60a8173c436d) |
| 2 | pass with mocks | 92 | 1 | 5.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/9c934f64-4006-4c4a-9697-81c1cf2978a9) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `2 tests failed due to asyncio event loop handling: test_handle_unknown_message_returns_false in both AsyncWindowPropertyMonitorMessageHandling and AsyncInteractionMonitorMessageHandling`

Attempt 2:

- 2 min: `RuntimeError: There is no current event loop in thread 'MainThread' in 2 test_monitors.py tests`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
