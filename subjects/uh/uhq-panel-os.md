# UHQ-Panel-OS

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/BloumeSAS/UHQ-Panel-OS, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/uhq-panel-os

## Pinned environment

- Project commit: `33c14043284b8fe94c6efe0fc6ed429e365c7778`
- Test commit: `33c14043284b8fe94c6efe0fc6ed429e365c7778`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.1 to 2.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 2.4 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/5fffccaf-b0a0-4322-8090-20a0c44f7fac) |
| 2 | pass | 100 | 12 | 2.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/fbd57e16-751f-4811-b88c-0e2ae3f03746) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js v18 was installed but project requires Node.js >=22`
- 1.5 min: `PostgreSQL 16 not installed on system`
- 0.5 min: `Project .npmrc set prefix to project dir causing npm global install failures`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
