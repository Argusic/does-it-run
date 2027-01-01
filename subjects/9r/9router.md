# 9router

**Verdict: runs.** Argusic Score 72.2 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/decolua/9router, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/9router

## Pinned environment

- Project commit: `39e36d3d0c849e0e01dfeacddf111edf892448fc`
- Test commit: `39e36d3d0c849e0e01dfeacddf111edf892448fc`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 17.6 to 42 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8.2 | 42 | 3 | 3 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/6c9de159-ad3b-4e6f-bf1e-43978c798ae8) |
| 2 | fail | 20 | n/a | 17.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/bd95c45c-cc5a-4818-b9da-de04e39d53ce) |
| 3 | pass | 96.67 | 33 | 21.3 | 6 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/aef10d04-7b98-40aa-a34c-744d58a3e1be) |

## What was observed on a clean machine

Attempt 1:

- 1.5 min: `Node.js v18.19.1 too old for Next.js 16 (requires >=20.9.0)`
- 0.5 min: `npm install in tests/ failed with Cannot read properties of null (reading edgesOut)`
- 1 min: `vitest 4.x native binding error for rolldown (missing @rolldown/binding-wasm32-wasi)`

Attempt 3:

- 3 min: `Node.js 18 too old for Next.js 16, reqires >=20.9.0`
- 2 min: `magic-string ESM-only in '@tailwindcss/node/nodemodules/' causes require() to fail`
- 3 min: `better-sqlite3 (optional) not installed, causing webpack build failure`
- 3 min: `@tailwindcss/oxide-linux-x64-gnu and lightningcss-linux-x64-gnu native bindings missing`
- 1 min: `sql.js WASM file missing from .next/standalone/node_modules/`
- 2 min: `vitest 4.x broke '@/' and 'open-sse/' import aliases`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
