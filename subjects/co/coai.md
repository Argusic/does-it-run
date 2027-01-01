# coai

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/coaidev/coai, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/coai

## Pinned environment

- Project commit: `3048a493eedcfe75de4d59afd5139847ad3195ed`
- Test commit: `3048a493eedcfe75de4d59afd5139847ad3195ed`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 15.4 to 17.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 17 | 17.7 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/87b2694e-f197-401e-9dea-c0ef8c868207) |
| 2 | pass with mocks | 92 | 15 | 15.4 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/0a26b55d-dc4e-43c7-a957-21d65bf7c7c3) |
| 3 | pass | 100 | 16 | 16.5 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/9adf6d84-8ddd-48b7-a802-00fde7088924) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go not installed in container`
- 1 min: `pnpm not installed`
- 4 min: `pnpm ignored build scripts for @swc/core and esbuild`
- 1 min: `SQLite migration error (duplicate column name)`
- 5 min: `Redis not available (server requires Redis)`

Attempt 2:

- 2 min: `Go binary not found`
- 1 min: `pnpm not in PATH`
- 1 min: `pnpm builds blocked (@swc/core, esbuild)`
- 3 min: `Frontend vite build failed: @lobehub/icons missing named export 'toc'`
- 5 min: `Redis-server not installed`
- `Migration error: duplicate column name task_id`

Attempt 3:

- 2 min: `Go not installed`
- 3 min: `pnpm 12 requires build approval for @swc/core and esbuild`
- 5 min: `@lobehub/icons v1.x exports toc as default but @lobehub/ui v6.x imports {toc} as named`
- 1 min: `MySQL not available`
- 4 min: `Redis not available; infinite retry loop leaked connections and crashed`
- 1 min: `Background process killed by SIGHUP`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
