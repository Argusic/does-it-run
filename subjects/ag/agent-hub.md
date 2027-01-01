# agent-hub

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ichikuruma22-star/agent-hub, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/agent-hub

## Pinned environment

- Project commit: `0b624405c24c3659b67ad6076a2cc42b7bd56abe`
- Test commit: `0b624405c24c3659b67ad6076a2cc42b7bd56abe`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 2; wall time 1.6 to 34.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 1.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/77a9d7dd-a14a-4f82-9b36-eca2fe0f2dd1) |
| 2 | pass | 100 | 34 | 34.9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/a78a2c90-2071-4108-a86a-58a2c6aadd2f) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `System Node.js v18.19.1 is too old (requires >=22.13.0). Project uses node:sqlite which needs Node 22.`
- 15 min: `Node.js official binaries ship SQLite without FTS5 support. FTS5 virtual table creation and triggers fail silently.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
