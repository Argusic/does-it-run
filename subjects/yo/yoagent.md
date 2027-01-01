# yoagent

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/yologdev/yoagent, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/yoagent

## Pinned environment

- Project commit: `2428f68da0982bdc1901881b3ab3d260ef288621`
- Test commit: `2428f68da0982bdc1901881b3ab3d260ef288621`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 11.7 to 13.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 13.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/acff05e6-e0ea-47db-81e2-4d1c165c0637) |
| 2 | pass | 100 | 11.12 | 11.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/3be2fbc5-0742-474c-9e0f-0ec6a413797c) |

## What was observed on a clean machine

Attempt 2:

- 0.5 min: `No Rust toolchain pre-installed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
