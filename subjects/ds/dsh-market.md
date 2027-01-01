# dsh-market

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/dsh-market/dsh-market, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/dsh-market

## Pinned environment

- Project commit: `d4f7a7962d1160e8d5d09fd9ab7f8669bad3ccd9`
- Test commit: `d4f7a7962d1160e8d5d09fd9ab7f8669bad3ccd9`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 4.1 to 10 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 4 | 4.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f2d8ee4e-d185-4f2b-83ea-7ec3fcf553ed) |
| 2 | pass | 100 | 1 | 4.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/11dcb1b7-67f8-4fd2-9e15-a5e6ce1246ff) |
| 3 | pass with mocks | 92 | 33 | 10 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/5a5b72cb-44d2-46b1-92bd-59336791f6e8) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `Node.js v18 doesn't have styleText export in node:util needed by rolldown/tsdown`

Attempt 3:

- 2 min: `npm install prepare script fails on Node 18 (tsdown/rolldown uses styleText from node:util, Node 20+ only)`
- 3 min: `vitest 4.x fails on Node 18, needs Node 20+`
- 2 min: `rolldown native binding missing after ignore-scripts install`
- 1 min: `Performance test threshold too tight for slow VM (9.33x vs 10x)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
