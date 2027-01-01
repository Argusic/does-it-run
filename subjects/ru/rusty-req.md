# rusty-req

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/KAY53N/rusty-req, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/rusty-req

## Pinned environment

- Project commit: `d4490a22805fd4d25ce5d36e93c5ce9b2c21ab71`
- Test commit: `d4490a22805fd4d25ce5d36e93c5ce9b2c21ab71`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4.6 to 5.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.02 | 5.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/1e365d69-05a6-43bc-abd0-82b5439631b4) |
| 2 | pass | 100 | 5 | 4.6 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/a8eceae0-e31f-4723-bf76-b0bf8fdf1c6c) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `maturin not installed`
- 2 min: `rustc/cargo not installed`
- 0.5 min: `patchelf not found during maturin build`
- 0.5 min: `externally-managed-environment prevents system pip`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
