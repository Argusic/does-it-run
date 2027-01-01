# 9routerx

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/yanstd888/9routerx, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/9routerx

## Pinned environment

- Project commit: `681cd472f56e1ea43150342d069c853684819415`
- Test commit: `681cd472f56e1ea43150342d069c853684819415`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 19.3 to 28.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 18 | 19.3 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/48965fde-f374-4ffb-8e52-bf743aaf6a88) |
| 2 | pass | 100 | 27 | 28.2 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/201144e7-e99d-4518-a791-130d060a448c) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go 1.27.5 not found in container`
- 4 min: `Bun not found and no unzip available`
- 2 min: `Node.js v18 too old for Vite 8 (missing node:util.styleText)`

Attempt 2:

- 2 min: `Go compiler not found in container`
- 4 min: `Bun not found in container`
- 3 min: `Node.js 18 too old for Vite 8/rolldown (missing node:util.styleText)`
- 1 min: `Playwright chromium browser missing for e2e tests`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
