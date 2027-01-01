# ATAC

**Verdict: runs.** Argusic Score 93.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Julien-cpsn/ATAC, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/atac

## Pinned environment

- Project commit: `e5daf666e5b5fc75eb787f1551083fdc37507ffb`
- Test commit: `e5daf666e5b5fc75eb787f1551083fdc37507ffb`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 4.5 to 14.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 14.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/82c3d525-b2a2-426b-af45-f7cefe52d827) |
| 2 | fail | 80 | 3.5 | 4.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/646b2450-53ff-4d8a-9df6-e42d80228674) |
| 3 | pass | 100 | 8 | 8.1 | 0 | 0 | standard | reviewed on 2026-12-28 | [run](https://argusic.com/run/86e19418-5984-4bb7-972a-e3777d9e20d6) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
