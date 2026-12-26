# skills

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/vercel-labs/skills, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/run/53ce24c4-3fe7-4d36-a370-73dfcff8a40d

## Pinned environment

- Project commit: `97dc068369c333513f644050f39315cb745d73d4`
- Test commit: `97dc068369c333513f644050f39315cb745d73d4`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 2.7 to 3 minutes
- Methodology: version 1.7, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 2.8 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/53ce24c4-3fe7-4d36-a370-73dfcff8a40d) |
| 2 | pass | 100 | 1.5 | 2.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/fa024ee5-bba3-4ec3-8775-a483bd6fe31b) |
| 3 | fail | 20 | n/a | 3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/414df592-2eb3-4cbc-936f-a711d1575726) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js v18.19.1 below required >=22.20.0`
- 0.5 min: `pnpm not installed on system`
- 0.5 min: `pnpm install --frozen-lockfile failed due to package.json modified by earlier npm install n`
- `scripts/execute-tests.ts runs tests as node subprocesses but tests require vitest runner`

Attempt 2:

- 1.5 min: `Node.js v18.19.1 is below the required >=22.20.0, cannot run TypeScript source directly`
- 0.5 min: `pnpm build uses 'node scripts/generate-licenses.ts' which requires TypeScript execution support`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
