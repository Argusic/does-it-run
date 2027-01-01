# Mote

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/mcncarl/Mote, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/mote

## Pinned environment

- Project commit: `3db8cb9685dd43600b665dc52fc127351456daec`
- Test commit: `3db8cb9685dd43600b665dc52fc127351456daec`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4.2 to 29.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8.5 | 29.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/df0c3fc4-9afc-4407-be6d-05b7f4f98eef) |
| 2 | pass | 100 | 0 | 4.2 | 0 | 0 | standard | reviewed on 2026-12-26 | [run](https://argusic.com/run/cf7d2882-4f67-4302-ab38-359b68994ddc) |

## What was observed on a clean machine

Attempt 1:

- 1.5 min: `BACKUP_PARENT_NOT_PRIVATE when using /tmp as backup parent (install-posix.py requires backup parents under 0700 permissions)`
- 0.5 min: `INSTALL_TRANSACTION_INPUT_MISMATCH from stale interrupted transaction journal from earlier failed attempt`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
