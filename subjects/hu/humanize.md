# humanize

**Verdict: runs.** Argusic Score 86 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/humanfia/humanize, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/humanize

## Pinned environment

- Project commit: `60cab7e69fbff07dd2968088df6a64c6e23accd6`
- Test commit: `60cab7e69fbff07dd2968088df6a64c6e23accd6`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 25.5 to 80.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 72 | 2.3 | 25.5 | 3 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/2c0195c2-cb5f-42f8-a3e4-a798df5555d4) |
| 2 | pass | 100 | 1.5 | 80.6 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/562e39d9-ee49-4cdc-a2ab-5f40a3321767) |

## What was observed on a clean machine

Attempt 1:

- `2 integration tests (test_tui_epics.py) timeout in Textual headless mode`
- `A few integration tests (test_tui_settings, test_tui_flows, test_tui_monitor) hang in headless environment and could not be tested`

Attempt 2:

- 15 min: `tests/unit/coganchor/agents/ tests with Fence(online=False) raised Unfenced because pidfd_getfd is unavailable in container`
- 5 min: `tests/unit/ subdirectories lacked __init__.py so relative imports failed`
- 3 min: `integration/test_anchor_serve: IPv6 bind failure (Cannot assign requested address)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
