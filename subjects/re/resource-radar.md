# Resource-radar

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ZiChuanLan/Resource-radar, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/resource-radar

## Pinned environment

- Project commit: `2dcb8d2671d1ec26512ad44ec49b1727f02e0875`
- Test commit: `2dcb8d2671d1ec26512ad44ec49b1727f02e0875`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 16.6 to 16.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 13 | 16.6 | 3 | 3 | standard | reviewed on 2026-12-31 | [run](https://argusic.com/run/cddc5208-2eab-4967-b5a7-b2b5dab2963e) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Node.js v18.19.1 is too old (requires >=22.5) - used n to install v22.19.0`
- 2 min: `.env file with ADMIN_TOKEN= and HOST=0.0.0.0 caused admin routes to return 403 in tests (config.ts loads .env and overrides test env vars)`
- 1 min: `.env file with AI_BASE_URL set caused pickDaily test to fail (AI enabled filters items with score < 70 and no codes)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
