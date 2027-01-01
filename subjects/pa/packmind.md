# packmind

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/PackmindHub/packmind, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/packmind

## Pinned environment

- Project commit: `ded906d148591dc534399aac4605bc3e1936c79e`
- Test commit: `ded906d148591dc534399aac4605bc3e1936c79e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 9.9 to 37.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 11 | 9.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/32d9121a-c7b9-4158-a0b4-08f2fd2a043a) |
| 2 | pass | 100 | 0.5 | 37.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/f5aaf838-90af-426a-92c6-c40a3eff2a50) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node v18 detected but project requires >=24.13.0. pnpm not found.`
- 1 min: `Missing tsconfig.base.effective.json referenced by all tsconfig files`
- 3 min: `CLI dist binary failed with 'Cannot find module minimatch'`

Attempt 2:

- 1 min: `missing tsconfig.base.effective.json - needed by all NX projects referencing it`
- 5 min: `CLI dist build failed to run due to missing runtime deps (minimatch etc)`
- `frontend:test flaky when parallelized with other projects (timeout in NX parallel run), but passes in isolation (165 test files, 2532 tests all passing)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
