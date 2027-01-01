# backend

**Verdict: runs.** Argusic Score 92.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/prod-forge/backend, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/backend

## Pinned environment

- Project commit: `9e3cb4a660074465ced049e5b8d1c010068dd41a`
- Test commit: `9e3cb4a660074465ced049e5b8d1c010068dd41a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 3.4 to 21.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 93.33 | 19 | 21.5 | 3 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/b464a647-7060-41d7-83d0-264adc1352a5) |
| 2 | pass with mocks | 92 | 16 | 3.4 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/486941b1-ff1e-4d6c-a5ef-30bf2c78d145) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js v18.19.1 too old (requires 24+); Prisma 7.10.1 blocked install`
- 6 min: `No Docker, PostgreSQL, or Redis available in container`
- 3 min: `E2E tests (testcontainers) cannot run without Docker daemon`

Attempt 2:

- 4 min: `Node.js version 18 installed but project requires >=24`
- 1 min: `npm install scripts blocked by allowScripts`
- 1 min: `JWT_SECRET not set in .env, app startup fails with validation error`
- 2 min: `Docker not available - cannot run e2e tests or start full app stack with PostgreSQL/Redis`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
