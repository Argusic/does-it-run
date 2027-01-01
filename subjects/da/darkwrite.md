# darkwrite

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/astudentinearth/darkwrite, licensed MPL-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/darkwrite

## Pinned environment

- Project commit: `463034d1d708124b6df6d74a22491b7f48be8f53`
- Test commit: `463034d1d708124b6df6d74a22491b7f48be8f53`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 5.6 to 9.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 9 | 9.6 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/d0edfd99-4abd-425d-8dd0-f5a441862f00) |
| 2 | pass | 100 | 12 | 5.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/57315336-0bf4-4839-be87-337176c76826) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js v18 available but project requires v22+`
- 1 min: `pnpm not found in base system`
- 1 min: `Missing @rolldown/binding-linux-x64-gnu optional dependency`
- 0.5 min: `@darkwrite/i18n package not built before frontend build`

Attempt 2:

- 2 min: `Node 18.19.1 too old for Vite 8 (needs 20.19+ / 22.12+)`
- 1 min: `Rollup native binding @rolldown/binding-linux-x64-gnu not installed as optional dep`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
