# project-nomad

**Verdict: runs.** Argusic Score 98.9 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Crosstalk-Solutions/project-nomad, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/project-nomad

## Pinned environment

- Project commit: `8dcb8ea2f05e7edda7292b15d565b77f6b9b14ad`
- Test commit: `8dcb8ea2f05e7edda7292b15d565b77f6b9b14ad`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 23.3 to 35 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 18 | 23.3 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/debd241a-79c8-4ee9-b46c-e50f5f8cd557) |
| 2 | pass | 100 | 28 | 35 | 6 | 6 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/8911de39-9d97-457c-8cfd-cff6be08f2fe) |
| 3 | pass | 96.67 | 21 | 24.6 | 6 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/a0a0dad6-e8c0-46a7-a329-41d02f739398) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Node.js v18 in container too old for project (needs v22)`
- 5 min: `Missing MySQL/MariaDB database server`
- 4 min: `Missing Redis server`
- 1 min: `drug_labels.spec.ts test assertion expects leading spaces stripped by .trim()`

Attempt 2:

- 3 min: `Node.js version 18 is too old (requires >=20) , ace CLI crashes with SyntaxError on regex flags`
- 8 min: `Redis not available , hungs on infinite retry loop`
- 9 min: `MySQL not available , app boot hangs waiting for DB`
- 2 min: `Database tables missing , kv_store table doesn't exist, 3 tests fail`
- 2 min: `drug_labels.spec.ts: whitespace assertion , expects leading spaces but flattenSection().trim() removes them`
- 4 min: `ollama_controller_chat.spec.ts: 3 tests fail , missing getModelInfo stub and wrong message count expectations`

Attempt 3:

- 3 min: `Node.js v18 lacks regex /v flag support needed by @poppinss/cliui and @japa/core`
- 1 min: `Missing URL env var in .env`
- 1 min: `APP_KEY too short (< 16 chars)`
- 3 min: `Redis not available for ioredis/BullMQ`
- 5 min: `MySQL not available (libaio.so.1 missing, cannot install system packages)`
- 2 min: `drug_labels.spec.ts test assertion expected leading spaces on trimmed string`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
