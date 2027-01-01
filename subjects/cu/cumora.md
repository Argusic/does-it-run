# cumora

**Verdict: runs.** Argusic Score 46.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/yetone/cumora, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/cumora

## Pinned environment

- Project commit: `2e8acd535f7a8993dc21cebf294aae382ddf089a`
- Test commit: `2e8acd535f7a8993dc21cebf294aae382ddf089a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 24.7 to 60 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 24.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/62690b85-d7ed-40f9-9581-8109860a5b31) |
| 2 | fail | 20 | n/a | 29.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/b4b8df86-d328-4bf0-9546-8f22a12d2ab8) |
| 3 | pass | 100 | 5 | 60 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/e038bb80-6f1e-4557-bd06-3e1dbd9dcb38) |

## What was observed on a clean machine

Attempt 3:

- 1 min: `Node.js v18 does not support import.meta.dirname (required by test files) and built-in test runner glob patterns`
- 2 min: `Redis not available - tests requiring Redis failed with ECONNREFUSED`
- 2 min: `PostgreSQL not available - tests needing real Postgres failed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
