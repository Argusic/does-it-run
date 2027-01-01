# tianji

**Verdict: runs.** Argusic Score 94.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/msgbyte/tianji, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/tianji

## Pinned environment

- Project commit: `1aba241d9a79d9c0e2c95f0721fbb4cef31e98a3`
- Test commit: `1aba241d9a79d9c0e2c95f0721fbb4cef31e98a3`
- Worker image digests: `sha256:4c3d41857be3a23db294bd830ae20afa2e3aa328c9b1acf1b30add6628aa2c66`, `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 13.8 to 34.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 35 | 34.7 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/08f05761-4a9f-4eb1-a732-096735c6cdce) |
| 2 | pass with mocks | 92 | 15 | 24.8 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/566618a8-5db9-454c-9e40-f0dab3324b2b) |
| 3 | pass | 100 | 12 | 13.8 | 7 | 7 | standard | reviewed on 2026-12-30 | [run](https://argusic.com/run/c1cd25c0-915d-47d6-b151-b8e5f9d7a752) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Node.js v18 installed but project requires Node 22.14+`
- 1 min: `pnpm test command failed because vitest binary not resolved from root`
- 1 min: `server type check caused OOM`
- 1 min: `client build caused OOM`
- 10 min: `PostgreSQL required for database-dependent tests`
- 1 min: `4 snapshot mismatches in warehouse insight SQL builder tests due to current-date offset`

Attempt 2:

- 2 min: `isolated-vm native build failed: missing -lz, -lbrotlidec, -lbrotlienc, -lcares, -lnghttp2, -licui18n, -licuuc, -licudata`
- 2 min: `Node.js v18.19.1 too old (requires >=22.14.0)`
- `Server segfaults on start without PostgreSQL (DATABASE_URL not set)`

Attempt 3:

- 2 min: `Node.js v18.19.1 installed but project requires >=22.14.0; downloaded and used Node.js v22.14.0 from a tarball`
- 3 min: `isolated-vm@5.0.4 native addon build failed: missing -dev symlinks for libz, libbrotli, libcares, libnghttp2, libicu`
- 1 min: `pnpm not found in PATH; needed 10.27.0`
- 2 min: `ClickHouse module threw at module level because createClient() was called even with empty CLICKHOUSE_URL`
- 3 min: `PostgreSQL not available for server startup`
- `Server test suite: 25 snapshot failures due to timezone-based date offsets (all are snapshot mismatches, not logic errors)`
- `client-sdk tests: 3/6 test files failed because pre-compiled CommonJS spec files can't import ESM-only vitest`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
