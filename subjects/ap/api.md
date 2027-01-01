# api

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/instant-dev/api, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/api

## Pinned environment

- Project commit: `500dd9a251a7b1381b0b0f58255dc434b69221f5`
- Test commit: `500dd9a251a7b1381b0b0f58255dc434b69221f5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 1 to 1.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 1.1 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/e9a9995f-7b1b-42d1-babd-c1ac5c34ec97) |
| 2 | pass | 100 | 0.1 | 1 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/403ec631-faef-481e-9fa1-56793ea1da7e) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `mocha@12 requires Node >=20.19`
- 1 min: `uuid@14 is ESM-only, breaks require()`

Attempt 2:

- 0.05 min: `mocha@12 requires Node >=20.19.0 but container has Node 18.19.1`
- 0.05 min: `uuid@14 is ESM-only, requires() from CJS gateway.js fails`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
