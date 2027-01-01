# dramaxis

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Agions/dramaxis, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/dramaxis

## Pinned environment

- Project commit: `03347b261d0545b987aa6c63f48e1d4c3c7294bd`
- Test commit: `03347b261d0545b987aa6c63f48e1d4c3c7294bd`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 11.2 to 13 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 11 | 11.2 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/d8112b99-107f-4e38-88b9-5aa32cd4e49f) |
| 2 | pass | 100 | 14 | 13 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/0a2f73ff-a940-4ef5-a2aa-b99d85f65e7b) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `pnpm package manager not found`
- 2 min: `Node.js 18 too old for Vite 7 (requires Node 20.19+/22.12+)`
- 1 min: `vite.config.ts uses import.meta.dirname (Node 20.11+ API) which fails on Node 18`
- 1 min: `pnpm rejected esbuild builds (approve-builds needed)`
- 1 min: `@tailwindcss/oxide-linux-x64-gnu native binding missing after Node upgrade`
- 5 min: `Tauri system library libwebkit2gtk-4.1-dev missing (no root access)`

Attempt 2:

- 4 min: `Node.js 18 too old for Vite 7.x (requires ^22.22.2 || ^24.15.0 || >=26.0.0)`
- 2 min: `vite.config.ts uses import.meta.dirname (Node 22+) which returned undefined on Node 18`
- 1 min: `pnpm blocked esbuild build scripts`
- 1 min: `TailwindCSS oxide native binding missing after Node upgrade`
- 2 min: `Tauri root crate won't build: missing libglib2.0-dev (libglib2.0.pc)`
- 1 min: `pnpm audit engines shows 12 packages need Node ^22.22.2, had 22.0.0 first`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
