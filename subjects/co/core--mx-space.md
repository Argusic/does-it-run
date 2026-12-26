# core

**Verdict: runs.** Argusic Score 99 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/mx-space/core, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/run/3ee999ee-6bd2-473b-8c0a-1ad72cdaa7ba

## Pinned environment

- Project commit: `993510e7fd691eb175f9d83d862b355d87c9298c`
- Test commit: `993510e7fd691eb175f9d83d862b355d87c9298c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 25.9 to 55.8 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 31 | 25.9 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/3ee999ee-6bd2-473b-8c0a-1ad72cdaa7ba) |
| 2 | pass | 98 | 56 | 55.8 | 10 | 9 | standard | not yet reviewed | [run](https://argusic.com/run/69816a87-bfa9-4da9-b122-5b386685afa2) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Node.js v18 (system) is below minimum >=26 requirement`
- 1 min: `pnpm is not bundled with Node v26.0.0 binary (corepack unavailable)`
- `rsync binary not available, backup encryption tests fail with exit code 127`
- `PostgreSQL not running (no Docker), 33 database-related tests fail`
- 5 min: `pnpm install needs --frozen-lockfile and slow download of many large packages`

Attempt 2:

- 3 min: `Node.js v18.19.1 installed but project requires >=26`
- 2 min: `pnpm not found`
- 8 min: `PostgreSQL not available`
- 1 min: `Redis not available`
- 2 min: `rsync command not found for backup tests`
- 1 min: `zip command not found for backup tests`
- 2 min: `PG_VERIFY_URL env var not set causing 34 integration tests to fail`
- 1 min: `SNOWFLAKE_WORKER_ID env var not set preventing app startup`
- 1 min: `Database schema not migrated preventing app startup (SchemaBehindError)`
- `Docker not available preventing archive-rehearsal test from running`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
