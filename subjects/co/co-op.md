# co-op

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/LeoBernazzoli/co-op, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/co-op

## Pinned environment

- Project commit: `7a9509779514d74a6ab302eb91f1474c4400191f`
- Test commit: `7a9509779514d74a6ab302eb91f1474c4400191f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 28.5 to 28.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 4 | 28.5 | 5 | 5 | standard | reviewed on 2026-12-31 | [run](https://argusic.com/run/4f4ed3de-8860-4e36-9708-d8479031d486) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Server requires Node.js >=22.13 for node:sqlite, but system has v18.19.1`
- 1 min: `Node 18 lacks --experimental-strip-types for .ts imports`
- `test/restack-order.test.mjs: ssh-keygen not installed in container`
- 2 min: `test/loopback.test.mjs: proxy relay link connection timing out`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
