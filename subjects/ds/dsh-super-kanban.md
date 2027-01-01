# dsh-super-kanban

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/topmindspace/dsh-super-kanban, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/dsh-super-kanban

## Pinned environment

- Project commit: `a56e9e58c958001f0ac7a52d7a0ef3b013cd77f9`
- Test commit: `a56e9e58c958001f0ac7a52d7a0ef3b013cd77f9`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3.6 to 4.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1 | 3.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/30a24c2a-0447-40ad-909b-f7de69c9e605) |
| 2 | pass | 100 | 3 | 4.3 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/01016e36-328c-4260-b178-a526e8066656) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `System Node.js is v18.19.1; project requires >=22.19.0`

Attempt 2:

- 1 min: `Node.js v18.19.1 is too old (requires >=22.19.0)`
- 1 min: `Missing platform dependency fflate (platform/node_modules was empty)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
