# openhawk

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/every-app/openhawk, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/openhawk

## Pinned environment

- Project commit: `4d8157a8300d543acf163a5acc6b30f491f55998`
- Test commit: `4d8157a8300d543acf163a5acc6b30f491f55998`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 14.6 to 56.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 15 | 14.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/2e19307e-3882-46f7-ad81-437466181ce4) |
| 2 | pass with mocks | 92 | 55 | 56.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/d8313d9d-015b-4981-b7b1-b0619f764266) |

## What was observed on a clean machine

Attempt 2:

- 12 min: `src/db/tables/migrations.test.ts 1 test failed: db.setAuthorizer is not a function - Node 24's built-in SQLite does not support setAuthorizer`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
