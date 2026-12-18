# electric-pglite

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/neondatabase/electric-pglite, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/run/ee887458-e71a-4a06-925b-191ae4e51998

## Pinned environment

- Project commit: `dbd6eb41c9aca5b655adf0f516c3c9888469a02c`
- Test commit: `dbd6eb41c9aca5b655adf0f516c3c9888469a02c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 6.1 to 16.1 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 15 | 7.7 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/ee887458-e71a-4a06-925b-191ae4e51998) |
| 2 | pass | 100 | 18 | 16.1 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/476aed08-0bbd-4a67-9856-81f2c5ecf216) |
| 3 | pass | 100 | 8 | 6.1 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/8d1bda9a-4b41-497f-95e9-2341af25ac54) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js v18 installed but >=20 required by package`
- 1 min: `pnpm not found on PATH`
- 1 min: `better-sqlite3 native build failed (node-gyp undici incompatibility)`
- 2 min: `postgres-pglite git submodule could not be cloned (auth required)`
- 1 min: `Workspace dependency packages not built`

Attempt 2:

- 1 min: `pnpm 9.7.0 not on PATH (npm global install needs root)`
- 3 min: `postgres-pglite git submodule empty; Docker unavailable to build WASM from source`
- 3 min: `Extension packages (pglite-age, pglite-tools, pglite-icu-full) fail to build , they need their own release WASM files`
- 5 min: `Node.js v18.19.1 below required >=20`

Attempt 3:

- `Node.js v18.19.1 is below the required v20; engine field in package.json warns about incompatibility`
- 1 min: `pnpm package manager not installed`
- 2 min: `WASM release binaries missing from packages/pglite/release`
- `better-sqlite3 native addon failed to build with node-gyp (undici/File is not defined on Node 18)`
- 1 min: `Workspace dependencies pg-protocol and pglite-utils not yet built`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
