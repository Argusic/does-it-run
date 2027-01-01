# excel

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/nusr/excel, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/excel

## Pinned environment

- Project commit: `0a7763aa39b42a0dbe06e1413b3beebfac54cb4c`
- Test commit: `0a7763aa39b42a0dbe06e1413b3beebfac54cb4c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 9.3 to 11.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 11.4 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/b4bb9dc7-133f-4cce-a789-9bc384f0393b) |
| 2 | pass | 100 | 2 | 9.3 | 6 | 6 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/4bc288fe-1788-41bb-8fc4-e821df36d737) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `yarn install triggers postinstall script that runs lerna build with Node 20+ features`
- 2 min: `lerna CLI uses import.meta.filename (undefined in Node 18) and require() of ES module`
- `vite 8.3.0 requires Node ^20.19.0 || >=22.12.0 , server/build unavailable on Node 18`
- `demo/backend requires @y/y peer dependency for websocket , cannot launch`

Attempt 2:

- 1.5 min: `yarn not available in the container`
- 1 min: `yarn install failed because @codecov/vite-plugin requires Node >= 20 (we have 18.19.1)`
- 1 min: `prepare script (husky && npm run build) fails because lerna 10 requires Node >= 20`
- 1.5 min: `vite@8 build fails: rolldown requires node:util.styleText (Node >= 21.7)`
- 2 min: `Backend server fails: @y/protocols has peer dep @y/y not installed`
- 2 min: `Backend server returns error on / endpoint: @koa/router uses .toReversed() which needs Node >= 20`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
