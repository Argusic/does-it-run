# pglite

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/electric-sql/pglite, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/pglite

## Pinned environment

- Project commit: `ae182ff8bd5ba4acb887d6c925d607a1498aa0b5`
- Test commit: `ae182ff8bd5ba4acb887d6c925d607a1498aa0b5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 5.2 to 12.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 5.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/e68c5efe-bcf3-4746-8d19-41cc37061198) |
| 2 | pass | 100 | 10 | 9.8 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/58132722-1dba-4313-90e5-57584fbadc67) |
| 3 | pass | 100 | 2.5 | 12.4 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/5300c723-d565-4d6f-843a-9da8d5172bef) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `Node.js 18 too old (required >=20)`
- `pnpm not installed`
- 1 min: `release/ dir missing (WASM binaries built via Docker, not available)`
- `Missing pglite.data file in dist/ and release/`

Attempt 3:

- 2 min: `pnpm not available - Node v18.19.1 instead of required >=20`
- 2 min: `WASM release binaries not in repo (requires Docker)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
