# feedlog

**Verdict: runs.** Argusic Score 97.5 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/linkcraftstudio/feedlog, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/feedlog

## Pinned environment

- Project commit: `7d760523d3be95c195fd3be2bf547b91a1ac5ce3`
- Test commit: `7d760523d3be95c195fd3be2bf547b91a1ac5ce3`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 11.2 to 14.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 95 | 13 | 14.1 | 4 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/d69d3104-6fc3-4aaa-b608-1b5c66de5492) |
| 2 | pass | 100 | 12 | 11.2 | 6 | 6 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/40da6cd3-bcf2-4069-bd84-3fe5fb098b55) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js v18 too old for Nuxt 4 (needs 22+)`
- 1 min: `pnpm not installed`
- 5 min: `No PostgreSQL 17+ available; root not available for apt`
- `5 pre-existing test failures: agent-v1 AI visibility test (Organization not found fixture issue), 4 inbox-scheduler help-indexing timing tests (race conditions in scheduler)`

Attempt 2:

- 1 min: `Node.js v18 not compatible (needs 22+)`
- `pnpm not found`
- 3 min: `No PostgreSQL server available`
- 2 min: `pgvector extension not available`
- 1 min: `DATABASE_URL with Unix socket host parameter rejected by postgres-js driver`
- `Production build preview connected to port 5432 instead of 5433`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
