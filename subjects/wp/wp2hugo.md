# wp2hugo

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ashishb/wp2hugo, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/wp2hugo

## Pinned environment

- Project commit: `88257d388405ce5f9fe3b76d0d5a5a39eb480bad`
- Test commit: `88257d388405ce5f9fe3b76d0d5a5a39eb480bad`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 5.4 to 7.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 7.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/e9378478-bfc6-4a62-9253-e76813164a30) |
| 2 | pass | 100 | 5 | 5.4 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/667f7198-4dcd-4938-839b-2d7b102cf20e) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `Go compiler not installed in container`
- 1 min: `Hugo static site generator not installed`
- 1 min: `Hugo v0.140.0 incompatible with PaperMod theme (needs >=0.158.0)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
