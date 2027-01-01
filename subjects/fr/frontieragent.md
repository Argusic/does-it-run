# FrontierAgent

**Verdict: runs.** Argusic Score 94.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ApodexAI/FrontierAgent, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/frontieragent

## Pinned environment

- Project commit: `a3c1be339c249ead2a16f3f4c9a1e7c21059e8fc`
- Test commit: `a3c1be339c249ead2a16f3f4c9a1e7c21059e8fc`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 4.2 to 39.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.1 | 39.9 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/5539c023-1991-4d83-8ae6-8072f0e0dc69) |
| 2 | pass with mocks | 92 | 3.2 | 10.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/82e01269-7641-42b7-a45a-39a6fc1bbcc1) |
| 3 | pass | 100 | 1.5 | 4.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/af6d2c32-00af-47cc-8bec-b97dd157257c) |

## What was observed on a clean machine

Attempt 1:

- 0.02 min: `uv not in PATH at start`
- `TUI tests (apodex/tests/test_tui.py, 170 tests) need a real Textual terminal`
- `test_a_slow_endpoint_fails has an intentional 90s mock-server delay, hangs outside its 120s timeout on single run`
- 10 min: `CLI --print mode failed to reach a standalone mock server due to asyncio httpx IPv6 resolution order and background process lifecycle in this shell; the project's own in-process MockLLMServer (used in test_hf_space_runtime.py) works correct`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
