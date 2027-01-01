# freebie-radar

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ZiChuanLan/freebie-radar, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/freebie-radar

## Pinned environment

- Project commit: `89e4796f38cda1371794da1d8bb5c337b539ef51`
- Test commit: `89e4796f38cda1371794da1d8bb5c337b539ef51`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 2.3 to 5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 7 | 2.3 | 3 | 3 | standard | reviewed on 2026-12-24 | [run](https://argusic.com/run/651eeb98-f550-48ad-98c1-a5f43a21e6b1) |
| 2 | pass | 100 | 8 | 3.2 | 4 | 4 | standard | reviewed on 2026-12-24 | [run](https://argusic.com/run/7d7944bc-15d0-4a73-b033-4575288f2fb3) |
| 3 | pass | 100 | 5 | 5 | 4 | 4 | standard | reviewed on 2026-12-24 | [run](https://argusic.com/run/467508b0-11e7-4801-a3d6-3a0146b21613) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js v18.19.1 installed by OS, project requires >=22.5`
- 2 min: `undici@8.12.4 requires Node.js >=22.19.0, not available in v22.14.0`
- 1 min: `pnpm v12 refuses to install without approving esbuild build scripts`

Attempt 2:

- 4 min: `System Node.js is v18.19.1 but project requires >=22.5; node:sqlite builtin missing`
- 2 min: `pnpm global install blocked by EACCES permissions`
- 1 min: `pnpm blocks esbuild build scripts by default`
- 1 min: `Vite build fails on Node 18 due to @tailwindcss/oxide native binding requiring >=22.19`

Attempt 3:

- 1 min: `System Node.js is v18.19.1 but project requires >=22.5`
- `pnpm not found in PATH`
- `pnpm install blocked esbuild build scripts`
- 1 min: `Vite build failed: @tailwindcss/oxide native binding missing (optional dep @tailwindcss/oxide-linux-x64-gnu not installed)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
