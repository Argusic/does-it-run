# Alexandrie

**Verdict: runs.** Argusic Score 96.4 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Smaug6739/Alexandrie, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/alexandrie

## Pinned environment

- Project commit: `036343c11fc75523705fa4baf665e8b9724695bf`
- Test commit: `036343c11fc75523705fa4baf665e8b9724695bf`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 10.3 to 27.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 97.14 | 10 | 10.3 | 7 | 6 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/e4b3fa43-e7b0-459d-b646-7a7b5e35608d) |
| 2 | pass with mocks | 92 | 28 | 11.6 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/66dd6d51-e76d-42c4-bd40-988a499487a4) |
| 3 | pass | 100 | 28 | 27.3 | 5 | 5 | standard | reviewed on 2026-12-27 | [run](https://argusic.com/run/9826595b-9939-4a3a-8123-45716e9f79c4) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go compiler not installed`
- 1 min: `Node.js v18.19.1 too old for Nuxt 4 (needs styleText from node:util)`
- 1 min: `MariaDB mysql client missing libncurses.so.5 and libtinfo.so.5`
- 2 min: `MinIO binary 410 Gone from dl.min.io`
- `Frontend npm peer dependency conflict with stylelint`
- 1 min: `moto_server missing Flask`
- `Backend tests expect pre-existing seed users not present in fresh database`

Attempt 2:

- 1 min: `No Go compiler - installed go1.26.12 from tarball`
- 6 min: `No MySQL/MariaDB server available and no root for apt`
- 2 min: `Node.js v18 too old for Nuxt 4 (styleText from node:util)`
- 2 min: `Migration 000001_init.up.sql failed with FK constraint (varchar vs bigint mismatch after later migrations)`
- `Test expectations mismatch: role value differs (test expects 1, backend provides 2), validation messages differ, permission model returns 403 vs 401`

Attempt 3:

- 3 min: `No Go, Bun, MySQL, or Node.js 20+ pre-installed`
- 2 min: `MySQL failed to start: missing libaio.so.1 and libncurses.so.6`
- 5 min: `MySQL process died immediately after fork`
- 2 min: `Frontend production build killed by OOM (SIGKILL)`
- 3 min: `Integration tests expected different error messages and role values than current backend`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
