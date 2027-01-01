# nextcrm-app

**Verdict: runs.** Argusic Score 98.6 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/pdovhomilja/nextcrm-app, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/nextcrm-app

## Pinned environment

- Project commit: `037342b80eadc4f920b6ca0bbc2ec45a2ce10db7`
- Test commit: `037342b80eadc4f920b6ca0bbc2ec45a2ce10db7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 28.8 to 29.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 28.8 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/32b43513-bad3-4a8b-9c13-cafac989355a) |
| 2 | pass | 97.14 | 22 | 29.5 | 7 | 6 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/1fb3767a-939b-4581-a395-f5e6fe041fb1) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js 18.19.1 below required >=22.12.0`
- 1 min: `No pnpm installed`
- 8 min: `PostgreSQL not available in container`
- 1 min: `Missing env vars: INNGEST_ID, MINIO_ENDPOINT, RESEND_API_KEY`
- `next build OOM during page data collection (122 workers)`

Attempt 2:

- 1 min: `Node.js v18 was installed (project requires >=22.12.0). Installed Node 22 via n.`
- 1 min: `pnpm not found. Installed via npm --global --prefix.`
- 6 min: `Docker unavailable - could not start PostgreSQL container. Embedded PostgreSQL binary extracted and initialized.`
- 3 min: `Prisma migration failed on pgvector extension not available. Downloaded and installed pgvector .so from Ubuntu pgvector deb package.`
- 1 min: `Test suite failed: 30 suites failed from missing INNGEST env vars.`
- 2 min: `Test suite failed: 2 suites failed - Resend API key not configured and vector embeddings tables missing.`
- `Next.js build fails with OOM due to limited container memory.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
