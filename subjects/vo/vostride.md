# vostride

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/vostride/vostride, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/vostride

## Pinned environment

- Project commit: `9b3872a837a29046589c135ea03fc0e0c3d1ae19`
- Test commit: `9b3872a837a29046589c135ea03fc0e0c3d1ae19`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 2; wall time 44.6 to 87 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | timeout | none | n/a | 87 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f48f8ab8-8f08-425d-9fe7-281ad42d8386) |
| 2 | pass | 100 | 30 | 44.6 | 3 | 3 | standard | reviewed on 2026-12-30 | [run](https://argusic.com/run/75eb0827-9808-4b44-a82d-a180a757ae35) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `System Node.js is v18.19.1 but project requires >=24`
- 1 min: `Bundled Appium requires Node >=24.15.0, downloaded Node 24.12.0 first`
- `Playwright Chromium browser binary not available in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
