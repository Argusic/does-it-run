# gopassbridge

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/gopasspw/gopassbridge, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/gopassbridge

## Pinned environment

- Project commit: `5da4522ee7768357577d8cace5d9f4ee69a7309d`
- Test commit: `5da4522ee7768357577d8cace5d9f4ee69a7309d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.2 to 2.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 2.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/fd2b3d20-16a0-42b2-87f6-4686c045803f) |
| 2 | pass | 100 | 5 | 2.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/f8e0959a-9616-43f3-a5ba-227e00a5d80a) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `Node.js v18 is too old for vitest 4.x / rolldown which requires ^20.19.0 or >=22.12.0`
- 1 min: `@rolldown/binding-linux-x64-gnu optional dependency not installed by pnpm`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
