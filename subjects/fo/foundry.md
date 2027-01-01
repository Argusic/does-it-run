# Foundry

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/promptise-com/Foundry, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/foundry

## Pinned environment

- Project commit: `816cec532485c03281dcc9c60ee585c3ef9dad34`
- Test commit: `816cec532485c03281dcc9c60ee585c3ef9dad34`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 7.6 to 33 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3.5 | 7.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/ad1af3b9-74b1-4206-a354-6431050ff0ae) |
| 2 | pass | 100 | 3.5 | 33 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/3316d7a0-4e82-4bb7-9d2b-5f5567cb20e7) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `test_runtime_triggers.py hung: test patched asyncio.sleep but code was refactored to use asyncio.wait_for(self._event.wait(), timeout=delay)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
