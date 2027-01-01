# anything-llm

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Mintplex-Labs/anything-llm, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/anything-llm

## Pinned environment

- Project commit: `58ae6fee08e10e649ca13d0cfc55598d90422cf8`
- Test commit: `58ae6fee08e10e649ca13d0cfc55598d90422cf8`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 14.8 to 20.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12.3 | 16.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/c8e4f9f4-6e3c-43a6-a31d-2da53120dc26) |
| 2 | pass | 100 | 0.5 | 20.3 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/1ef349b1-42db-41f9-acd2-3f1bffc744ff) |
| 3 | pass | 100 | 5.5 | 14.8 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/d3266940-9988-42d1-93b3-547a78724a68) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `Production mode fails because server/.env is not created by yarn setup:envs (only .env.development is). STORAGE_DIR env var is missing, causing a crash in server/utils/files/index.js at path.resolve().`

Attempt 2:

- 2 min: `server/utils/MCP/hypervisor/index.js #setupConfigFile() hardcoded storage path ignoring STORAGE_DIR in dev mode, breaking 6 MCP hypervisor tests`
- 1 min: `server/utils/files/index.js generatedImagesPath hardcoded storage path ignoring STORAGE_DIR in dev mode, breaking generate-image test`

Attempt 3:

- 1 min: `yarn not in PATH from npm -g install due to permissions`
- 8 min: `collector yarn install hung on initial run (likely Puppeteer Chrome download)`
- 0.5 min: `root project node_modules not installed (jest binary missing)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
