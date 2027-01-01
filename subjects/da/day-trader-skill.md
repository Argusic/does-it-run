# day-trader-skill

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Jakeschincariol/day-trader-skill, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/day-trader-skill

## Pinned environment

- Project commit: `3d0f4ef6986f4984b7c6bd46f7ff4f87744c3abd`
- Test commit: `3d0f4ef6986f4984b7c6bd46f7ff4f87744c3abd`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 1.6 to 4.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 3.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/e60bc80e-cd5e-4b3c-bff3-6d5e3d0347db) |
| 2 | pass | 100 | 0 | 1.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/1d0a070a-fa60-43f1-8852-4b673e1fc237) |
| 3 | pass | 100 | 0 | 4.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/501bb1c9-7a18-4ab4-9afc-9d443bfa4da9) |

## What was observed on a clean machine

Attempt 2:

- `test_repo.py fails when run directly due to _load module not on PYTHONPATH`

Attempt 3:

- 8 min: `test_still_busy_is_one_plain_error failed: the test's fixture date (2026-10-19) was 61 days before the current real date (2026-12-19), so chart_range raised a 60-day limit error before the 429 retry logic could be exercised`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
