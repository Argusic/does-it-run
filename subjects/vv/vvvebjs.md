# VvvebJs

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/givanz/VvvebJs, licensed Apache-2.0, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/vvvebjs

## Pinned environment

- Project commit: `1acbab7ebfe3e7b004f1f18c039d26550fc04bd8`
- Test commit: `1acbab7ebfe3e7b004f1f18c039d26550fc04bd8`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 3.6 to 8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/e69bea1d-1226-4159-b1f1-45054e857efb) |
| 2 | pass | 100 | 7.3 | 8 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/4d930135-5635-44b4-ad3a-fbbdf0dc7bcf) |
| 3 | pass | 100 | 1 | 3.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/100b50bf-396c-4644-afa8-c70641951804) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `Submodule demo/landing directory was empty (not checked out)`
- `node-sass compiled for Node NODE_MODULE_VERSION 108 but system has 109, breaking gulp SCSS compilation`

Attempt 3:

- 2.5 min: `Git submodule demo/landing was not initialized (empty directory)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
