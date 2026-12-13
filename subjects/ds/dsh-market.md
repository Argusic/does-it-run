# dsh-market

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/dsh-market/dsh-market, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/dsh-market

## Pinned environment

- Project commit: `d4f7a7962d1160e8d5d09fd9ab7f8669bad3ccd9`
- Test commit: `d4f7a7962d1160e8d5d09fd9ab7f8669bad3ccd9`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4.1 to 4.6 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 4 | 4.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f2d8ee4e-d185-4f2b-83ea-7ec3fcf553ed) |
| 2 | pass | 100 | 1 | 4.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/11dcb1b7-67f8-4fd2-9e15-a5e6ce1246ff) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `Node.js v18 doesn't have styleText export in node:util needed by rolldown/tsdown`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
