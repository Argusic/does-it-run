# liquid-glass

**Verdict: runs.** Argusic Score 90 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/bilalgursen/liquid-glass, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/liquid-glass

## Pinned environment

- Project commit: `81a9f3aa223391c22fc56289734bfc2e73143d9c`
- Test commit: `81a9f3aa223391c22fc56289734bfc2e73143d9c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 2; wall time 2.5 to 2.7 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 80 | 0.9 | 2.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/f4592d71-678e-4973-80c2-5b1573d87c26) |
| 2 | pass | 100 | 2.5 | 2.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/a989f51a-a15c-4d3f-8068-db32d5b23123) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `Node.js 18 lacks node:util required by rolldown (Vite 8)`

Attempt 2:

- 0.02 min: `pnpm not found in container`
- 0.1 min: `Node.js 18.19.1 too old , rolldown requires Node >=20 for node:util styleText`
- 0.05 min: `rolldown native binary missing after first install (ran under Node 18 which didn't trigger optional dependency)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
