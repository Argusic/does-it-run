# PeakCut

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/haziqahmedqasmi/PeakCut, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/peakcut

## Pinned environment

- Project commit: `7834f805e871dfb865291191ca26df0d493c9d44`
- Test commit: `7834f805e871dfb865291191ca26df0d493c9d44`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 2; wall time 13.9 to 28.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1 | 28.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/13a778da-a6be-4153-934e-dbb070df3cf4) |
| 2 | fail | 20 | n/a | 13.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/224a9d9a-bea9-45b7-978f-1ec5799a510e) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `test_limits.py failed with 'Recording isn't possible on this server yet: its speech model is missing' because the test uses a temp data folder without the speech model, but live.start_session() checks transcribe.model_ready() before proceed`
- `tests/test_load_queue.py 'sees a fully loaded processor' failed: CPU burn processes could not push aggregate CPU above 14% (threshold is >80%) on a 192-core machine`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
