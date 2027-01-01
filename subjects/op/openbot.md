# OpenBot

**Verdict: runs.** Argusic Score 87.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/CopilotKit/OpenBot, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/openbot

## Pinned environment

- Project commit: `3c73cf00efba46122dfd0447485e2b61f1d6a2cd`
- Test commit: `3c73cf00efba46122dfd0447485e2b61f1d6a2cd`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 43.3 to 93.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | timeout | none | n/a | 93.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/b1100af3-7b7a-40c9-a7b2-c8608d9c0969) |
| 2 | fail | 77.14 | 6 | 48.9 | 7 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/38f37d69-8f60-4ac9-b85f-28e8a15c79c8) |
| 3 | pass | 97.5 | 55 | 43.3 | 8 | 7 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/6c57db44-e0f9-4d64-ba31-221d548fc050) |

## What was observed on a clean machine

Attempt 2:

- 3 min: `bun not installed`
- 1 min: `agent-computer dependencies missing (playwright)`
- 1 min: `agent-langgraph dependencies missing`
- 2 min: `agent-mastra dependencies missing`
- `Docker not available (compose tests fail)`
- `PostgreSQL not available (14 integration test files fail)`

Attempt 3:

- 3 min: `Bun not installed`
- 2 min: `Non-workspace package dependencies not installed`
- 8 min: `PostgreSQL not available`
- 2 min: `pgvector extension not installed`
- 1 min: `TEST_DATABASE_URL not set`
- 20 min: `.env vars leaking into child processes in tests`
- 2 min: `Audit retention test failing due to leftover data`
- `Docker not available`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
