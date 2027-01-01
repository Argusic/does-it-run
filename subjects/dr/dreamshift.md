# dreamshift

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/dreamshiftdev/dreamshift, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/dreamshift

## Pinned environment

- Project commit: `ae58dd26dbd40183a3daf1d85abedf5ec0655363`
- Test commit: `ae58dd26dbd40183a3daf1d85abedf5ec0655363`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 2; wall time 6.5 to 37.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 6.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/6f41df2a-8593-4847-b98d-9c05cce91f22) |
| 2 | pass | 100 | 37 | 37.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/dc77f2a0-57b4-4055-81e3-063fcae4b33a) |

## What was observed on a clean machine

Attempt 2:

- `build-chrome-extension.test.mjs: unzip not installed , needed to read Chrome extension zip manifest`
- `build-chrome-extension.test.mjs: unzip not installed , bytes comparison between builds`
- `server-backup.test.mjs: sqlite3 not installed , needed for Headscale DB dump consistency test`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
