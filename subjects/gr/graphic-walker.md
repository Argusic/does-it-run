# graphic-walker

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Kanaries/graphic-walker, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/graphic-walker

## Pinned environment

- Project commit: `869f5af40fbdf7d1e4266b3df62d9dd6d8b5f728`
- Test commit: `869f5af40fbdf7d1e4266b3df62d9dd6d8b5f728`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 6 to 12.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 14 | 12.6 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/6cb8ae30-0685-43d7-8c00-9b79471d2153) |
| 2 | pass | 100 | 20 | 6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/150812bb-c76e-46f5-ba26-c53ad8a70bcc) |
| 3 | fail | 20 | n/a | 7.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/d382c65b-8108-4d02-8b42-001b21ae8356) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node engine constraint >=20.0.0 unmet by container's Node 18.19.1`
- 1 min: `yarn not pre-installed in container`
- `duckdb-wasm-computation build crashes with OOM/core dump (exit 134)`

Attempt 2:

- 3 min: `Node.js v18 was installed but the project requires >=20`
- 1 min: `Yarn was not installed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
