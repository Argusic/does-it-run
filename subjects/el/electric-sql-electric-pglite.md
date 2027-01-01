# electric-sql/electric-pglite

**Verdict: runs.** Argusic Score 96.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/electric-sql/electric-pglite, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/electric-sql-electric-pglite

## Pinned environment

- Project commit: `dbd6eb41c9aca5b655adf0f516c3c9888469a02c`
- Test commit: `dbd6eb41c9aca5b655adf0f516c3c9888469a02c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 8.5 to 20.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 90 | 33 | 8.5 | 4 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/fa0ad0d6-a78f-4407-935a-02e5274454ba) |
| 2 | pass | 100 | 15 | 20.8 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/628f0dc8-1e30-4393-8e9e-9fcfc8db2583) |
| 3 | pass | 100 | 3.5 | 9.2 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/aee5c29d-e583-4ee5-af3d-b39314e959b9) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js 18.19.1 instead of required >=20 - used successfully anyway`
- 2 min: `pnpm not installed system-wide - installed via npm locally`
- 3 min: `Docker not available for WASM build - had to download pre-built binaries from npm`
- 1 min: `pglite-age extension failed to build - missing AGE WASM binary`

Attempt 2:

- 2 min: `Node.js v18.19.1 installed but project requires >=20`
- 1 min: `pnpm not found in PATH`
- 2 min: `Docker not available, cannot build Postgres WASM from source`
- 1 min: `vitest --pool=forks causes hanging with certain test combinations`
- 1 min: `tests/query-sizes.test.ts hangs due to 128MB data test`

Attempt 3:

- 2 min: `Node.js v18 is too old (needs >=20)`
- 0.5 min: `pnpm not installed`
- 1 min: `WASM binaries not present in repo (requires Docker build)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
