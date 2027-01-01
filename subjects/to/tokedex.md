# Tokedex

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ArtificialAnalysis/Tokedex, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/tokedex

## Pinned environment

- Project commit: `7fdcf42a52fddb1c1428460f283ca2f8959af7b5`
- Test commit: `7fdcf42a52fddb1c1428460f283ca2f8959af7b5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 19.9 to 26.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 46 | 26.5 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/013af629-ca32-4e67-8e16-c424e3cdc7aa) |
| 2 | pass | 100 | 12 | 19.9 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/fffb2391-c758-4484-8dfb-c2408b90366f) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Container had Node.js 18.19.1 but the project requires 22.23.4+`
- 2 min: `Gateway started but reported 'dashboard missing or unreadable'`
- 1 min: `3 SDK tests failed with BatchClientError about missing TOKEDEX_BATCH_RECEIPT_SECRET`
- `Gateway and CLI full Vitest projects hang (need Docker/Testcontainers for Postgres/Redis adapter tests)`

Attempt 2:

- 3 min: `Node.js v18 too old; requires ^22.23.4 || ^24.22.1 || ^26.12.1`
- 1 min: `pnpm not available with v18 npm`
- 1 min: `Build-only dependencies (esbuild, protobufjs, etc.) blocked by pnpm without approval`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
