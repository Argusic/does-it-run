# openfilm

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/openfilm/openfilm, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/openfilm

## Pinned environment

- Project commit: `6de41abd8326658dd07952d01cebdf6282510ec5`
- Test commit: `6de41abd8326658dd07952d01cebdf6282510ec5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 6.3 to 47.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 20.9 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/020d6225-0dcc-484c-b98f-92515133a554) |
| 2 | pass | 100 | 3 | 6.3 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/021239b4-03ca-4d06-aebb-078bc9a207bc) |
| 3 | pass | 100 | 1.5 | 47.2 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/1fbd758d-81ca-450f-9796-fd47027503f4) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node 18.19.1 installed but project requires >=22.18`
- 1 min: `pnpm not available, corepack signature verification failed`
- 2 min: `Playwright browsers not installed`
- 1 min: `tsx (--import tsx) not resolvable from workspace packages`
- 1 min: `Test command missing --import tsx flag for .ts test files`

Attempt 2:

- 1 min: `Node.js v18.19.1 below the required >=22.18`
- 1 min: `pnpm not installed and corepack unavailable`
- 1 min: `Playwright browser binary missing`

Attempt 3:

- 0.3 min: `Node.js v18.19.1 installed but >=22.18 required`
- 0.1 min: `pnpm not found (corepack unavailable on Node 18)`
- 0.5 min: `Playwright browsers not installed for playwright-core 1.61.1 (chromium_headless_shell-1228 missing)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
