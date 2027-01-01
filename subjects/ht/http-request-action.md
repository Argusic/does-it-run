# http-request-action

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/fjogeleit/http-request-action, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/http-request-action

## Pinned environment

- Project commit: `f98bb26551cd1af7d3eb2674578a80754ece88db`
- Test commit: `f98bb26551cd1af7d3eb2674578a80754ece88db`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 4.3 to 5.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 15 | 5.8 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/6e28fb61-1d39-4cf8-92bd-edf340f5944f) |
| 2 | pass with mocks | 92 | 3 | 4.3 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/774f85af-a793-49dc-9577-a7cfe679e01c) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js v18 in container (package.json requires >=24). npm install succeeded with EBADENGINE warnings.`
- 2 min: `yargs@18 (ESM-only) not compatible with Node 18 require(). CLI failed to load.`
- 2 min: `CLI script called request() without await, so process exited before HTTP request completed.`
- 2 min: `npm run build failed: @vercel/ncc@0.44.1 throws 'N.hash is not a function' on Node 18.`

Attempt 2:

- 2 min: `Node.js 18.19.1 in container does not satisfy >=24.0.0 requirement; yargs v18 ESM-only fails with require()`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
