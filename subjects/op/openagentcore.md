# OpenAgentCore

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/MiniMax-AI/OpenAgentCore, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/openagentcore

## Pinned environment

- Project commit: `daeb75465fac518ccd336f5e34b251eb136dcefe`
- Test commit: `daeb75465fac518ccd336f5e34b251eb136dcefe`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 13.8 to 48.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 48 | 48.6 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/52cd7450-87bd-4ea1-b3d5-6627e1f4ac5c) |
| 2 | pass with mocks | 92 | 12 | 13.8 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/c41b2bd9-6a90-48e1-91d2-2b40b8d20867) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go compiler not found in container`
- 5 min: `PostgreSQL not installed , all Core database tests would be skipped`
- 1 min: `pnpm not installed , needed for web/frontend builds and tests`

Attempt 2:

- 1 min: `Go not found in container`
- 1 min: `Node.js v18.19.1 , project requires 22.13+`
- 1 min: `pnpm not found (npm install -g failed due to perms)`
- 1 min: `gofmt not found in PATH in Python subprocess`
- `placement tests: 'unqualified workspace filesystem'`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
