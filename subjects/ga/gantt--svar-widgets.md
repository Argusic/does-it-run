# gantt

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/svar-widgets/gantt, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/run/46fb186e-8757-4830-861c-b8c422e01abc

## Pinned environment

- Project commit: `2ffa82213baec254e2f25a324269d75dffcb3d5e`
- Test commit: `2ffa82213baec254e2f25a324269d75dffcb3d5e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 24.6 to 24.6 minutes
- Methodology: version 1.4, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Run page |
|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 23.4 | 24.6 | 7 | 7 | [run](https://argusic.com/run/46fb186e-8757-4830-861c-b8c422e01abc) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Node.js v18.19.1 lacks Array.toSorted() used in DataStore.ts`
- 1 min: `Missing package 'wx-lib-state' imported in store/src/sidebar.ts`
- 1 min: `Missing store/src/pro/ResourceDataTree.ts (PRO stub not shipped with OSS)`
- 1 min: `Missing store/src/pro/wbs.ts (PRO stub not shipped with OSS)`
- 1 min: `.toSorted() transpiled incorrectly by esbuild in vitest pipeline`
- `128 store tests fail because isCommunity() returns true, disabling all PRO features (calendars, resources, baselines, undo/redo, autoscheduling, critical path, groupBy, split tasks, rollups, unscheduled tasks, history, WBS, clipboard)`
- `Dev server fails with EMFILE (too many open files) in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
