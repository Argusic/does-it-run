# redux

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/reduxjs/redux, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/redux

## Pinned environment

- Project commit: `56abca4749921d68f40cda20afd2043af9751f72`
- Test commit: `56abca4749921d68f40cda20afd2043af9751f72`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 2.6 to 20.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1 | 20.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/71d4189b-2601-4175-8f34-380857524476) |
| 2 | pass | 100 | 20 | 5.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/b08eef24-d9d2-453c-a549-903a618bc4f3) |
| 3 | pass | 100 | 8 | 2.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/024b9dfe-e8c3-4a1d-bd6b-41df1498c02b) |

## What was observed on a clean machine

Attempt 1:

- 4 min: `Node.js v18.19.1 system Node is too old for native optional dependencies (oxfmt, oxlint, rolldown all require >=20.19 or >=22.12); native binaries not downloaded by pnpm install`

Attempt 2:

- 10 min: `Node.js v18.19.1 is too old for pnpm 11 (requires >=22.13), and pnpm 7/9 reject the lockfile format`

Attempt 3:

- 3 min: `pnpm-workspace.yaml written for pnpm 11 syntax (allowBuilds + no packages field), but only pnpm 9 is installable on the available Node 18.19.1 (pnpm 11 requires Node >=22.13)`
- 2 min: `Build fails: tsdown imports node:util.styleText (added in Node 21.7), but environment has Node 18.19.1`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
