# Trail-Code

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/trailhq/Trail-Code, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/trail-code

## Pinned environment

- Project commit: `8dc7a63b26dc1b8137bacc33390b6ed6279c1212`
- Test commit: `8dc7a63b26dc1b8137bacc33390b6ed6279c1212`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 10.6 to 86.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 14 | 86.6 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/ca111e71-0d8e-404d-af22-9d08529d252c) |
| 2 | pass | 100 | 2.5 | 10.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/effdcd0d-9a93-43b7-b08b-11ed0cb6099f) |
| 3 | pass | 100 | 16 | 13.2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/c9a5284d-d946-4985-b120-2f314f9c4e30) |

## What was observed on a clean machine

Attempt 1:

- 20 min: `npm test failed 1 subtest: "a process killed while holding the lock releases it" (test/graph-refresh.test.ts) , the spawned 'node -e' child died with SyntaxError "await is only valid in async functions" on Node 18, which runs -e as CommonJS`
- 12 min: `The full test suite never printed while run through 'npm test' redirected to a file in this shell because the runner's buffered output stayed empty and a child from test/viz-serve.test.ts wedged in ep_poll for ~22 minutes (an environment qu`

Attempt 2:

- 1 min: `Node.js v18.19.1 is too old (project requires >=20)`
- 0.5 min: `2 tests fail: remembered install hint file is group-writable due to umask 0002, shim rejects it`

Attempt 3:

- 5 min: `rememberInstall created file with mode 664 (group writable), shim security check rejects it`
- 5 min: `Child process with -e and top-level await fails on Node 18 (CommonJS default)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
