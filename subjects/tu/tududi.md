# tududi

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/chrisvel/tududi, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/tududi

## Pinned environment

- Project commit: `7f5da6d152115265cd2a60ae827d0c967e67eebc`
- Test commit: `7f5da6d152115265cd2a60ae827d0c967e67eebc`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 70.5 to 92 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 80.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/80bf8e50-2781-4100-b697-f276750c677d) |
| 2 | pass | 100 | 1 | 70.5 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/67b435f6-d9f3-44c7-8cec-5033e445d28a) |
| 3 | timeout | none | 1 | 92 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/a7c4229b-189e-43ee-a7fe-050f4f8c67e7) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `jose v6 is ESM-only, cannot be require()d by oidc/service.js on Node 18`
- 2 min: `MCP SDK CJS output uses globalThis.crypto.randomUUID() which is undefined on Node 18 without --experimental-global-webcrypto`

Attempt 2:

- 8 min: `MCP SDK uses bare 'crypto.randomUUID()' unavailable in Jest VM (Node 18 CJS)`
- 5 min: `jose v6 is ESM-only; require() fails in Node 18 CJS`
- 5 min: `Frontend test mock for useStore missing getState() method`
- `OOM when running all backend tests in parallel (container memory limit)`

Attempt 3:

- 2 min: `jose v6 is ESM-only and cannot be require()'d from CommonJS in Node 18, breaking app startup outside Jest`
- 15 min: `Jest caps maxWorkers at 4 on this system; when more test files than workers run sequentially in the same worker, the module registry persists and the sequelize singleton points to a stale/closed database file, causing sync() to hang`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
