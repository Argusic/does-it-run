# thesvg

**Verdict: runs.** Argusic Score 98.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/glincker/thesvg, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/thesvg

## Pinned environment

- Project commit: `fa87032438a21826df5a4fbb0e6b0ce9d02147d6`
- Test commit: `fa87032438a21826df5a4fbb0e6b0ce9d02147d6`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 3.1 to 9.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 95 | 12 | 3.1 | 4 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/a5b7f4a5-dc31-4dc3-8965-4ae187a7f404) |
| 2 | pass | 100 | 6 | 5.5 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/8bc96776-799e-4a0f-84e5-482925856ee8) |
| 3 | pass | 100 | 2 | 9.9 | 6 | 6 | standard | reviewed on 2026-12-29 | [run](https://argusic.com/run/87240936-d55d-4287-a38a-54ecca04e66b) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `pnpm lockfile supply-chain policy violation due to stale lockfile`
- 3 min: `Node 18.19 too old for rolldown/vitest (needs node:util styleText)`
- 1 min: `Missing @rolldown/binding-linux-x64-gnu native binding (optional dep not pulled by pnpm)`
- `pnpm.overrides in package.json ignored by pnpm 12 (non-fatal warning)`

Attempt 2:

- 0.5 min: `pnpm not installed globally - EACCES on npm install -g`
- 1 min: `pnpm 12.x rejects ignored build scripts (core-js, esbuild, unrs-resolver, workerd)`
- 1 min: `pnpm.overrides in package.json not supported by pnpm 12.x - caused out-of-sync lockfile on test run`
- 1 min: `Node 18 too old for rolldown/vitest - node:util.styleText not available`

Attempt 3:

- 1 min: `pnpm not available in PATH`
- 1 min: `pnpm.overrides in package.json not read by pnpm v12`
- 1 min: `@tailwindcss/oxide-linux-x64-gnu optional dependency not installed`
- 1 min: `react-dom 19.2.8 mismatched with react 19.3.1`
- 2 min: `Next.js 16.4.2 security advisory blocks dev server`
- 2 min: `Node.js 18.19.1 too old for Next.js 16 (requires >=20.9.0)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
