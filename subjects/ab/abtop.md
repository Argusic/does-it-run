# abtop

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/graykode/abtop, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/abtop

## Pinned environment

- Project commit: `4b96568666c1f3b887202d14b0a1c6171315e520`
- Test commit: `4b96568666c1f3b887202d14b0a1c6171315e520`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 1.6 to 8.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2.5 | 8.8 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/741cba9c-2e37-4d91-a3cd-6bdc76d8ae95) |
| 2 | pass | 100 | 2 | 1.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/a7b5f38d-2027-4f4d-89a4-28beb4e860b4) |
| 3 | pass | 100 | 23 | 2.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/9d5c2dd6-c41d-45d3-8565-4638abba67b7) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Rust toolchain not found`
- `sqlite3 not installed`
- `abtop --help fails with Os error: No such device or address`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
