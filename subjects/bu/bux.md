# bux

**Verdict: runs with mocks.** Argusic Score 86 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/browser-use/bux, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/bux

## Pinned environment

- Project commit: `f17c1b31d6688dd92e745ade650e00d46b4dc4da`
- Test commit: `f17c1b31d6688dd92e745ade650e00d46b4dc4da`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 2; wall time 3.8 to 3.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.05 | 3.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/465b369a-33cf-46d1-8dfb-d84c3a020838) |
| 2 | fail | 80 | 5 | 3.8 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/5d263d07-8c3c-4421-85a2-c7c0d264135f) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `test_login_flow.py::test_forced_claude_login_restarts_existing_shell failed: save_state tries to write to /etc/bux/tg-state.tmp which doesn't exist in the container`

Attempt 2:

- 1 min: `test_login_flow.py: save_state writes to /etc/bux/tg-state.tmp which is unwritable in container`
- 1 min: `test_login_flow.py: assertion call order didn't match actual code path (invalidate called before kill)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
