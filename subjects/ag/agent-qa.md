# agent-qa

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/vostride/agent-qa, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/agent-qa

## Pinned environment

- Project commit: `9b3872a837a29046589c135ea03fc0e0c3d1ae19`
- Test commit: `9b3872a837a29046589c135ea03fc0e0c3d1ae19`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 2; wall time 82.6 to 87 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 2 | 82.6 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/68ef1fbb-aa94-4e43-b23a-72124330dafd) |
| 2 | timeout | none | n/a | 87 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/5e9b6fa6-07ac-48fa-af8b-30c86df69bff) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js v18.19.1 installed but project requires Node.js 24+`
- 1 min: `pnpm not found`
- 2 min: `Playwright Chromium browser not installed , web package tests failed with 'Real Chromium required'`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
