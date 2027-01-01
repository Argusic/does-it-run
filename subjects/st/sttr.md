# sttr

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/abhimanyu003/sttr, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/sttr

## Pinned environment

- Project commit: `a024bff2c27b88a267ff7cbc7d72800ef07846fe`
- Test commit: `a024bff2c27b88a267ff7cbc7d72800ef07846fe`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4 to 5.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 4 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/a5cfee68-e07a-42c0-982b-ac1c3582c78b) |
| 2 | pass | 100 | 5 | 5.3 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/54b455c2-daa7-466b-b21e-6ce738cd0b42) |

## What was observed on a clean machine

Attempt 2:

- 3 min: `Go (golang) compiler not found in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
