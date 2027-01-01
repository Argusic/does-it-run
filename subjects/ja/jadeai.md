# JadeAI

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/LingyiChen-AI/JadeAI, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/jadeai

## Pinned environment

- Project commit: `02388edf65e0eed01a14fe3a6c4b6be52664b6db`
- Test commit: `02388edf65e0eed01a14fe3a6c4b6be52664b6db`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 6.9 to 13.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 7 | 6.9 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/660cd9b3-cfb6-48ac-a5ee-7946e602a8b2) |
| 2 | pass | 100 | 15 | 13.1 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/2491d91a-887c-4b80-a6b9-db498536ca5f) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `pnpm not installed`
- 4 min: `better-sqlite3@13.0.3 segfault on Node.js 18 , it requires NAPI v10 but Node 18 only provides NAPI v9`

Attempt 2:

- 1 min: `pnpm not found in path`
- 5 min: `better-sqlite3@13.0.3 segfaults on Node 18 (NAPI_VERSION=10 not supported by Node 18's NAPI max of 9)`
- 1 min: `crypto.randomUUID() global not available in Node 18 file-module scope (only REPL)`
- 1 min: `Next.js 16 requires Node >=20.9.0`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
