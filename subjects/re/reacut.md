# ReaCut

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Xiangyu-CAS/ReaCut, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/reacut

## Pinned environment

- Project commit: `6efefab2565b98c0ae122bc667257b3aa46e4896`
- Test commit: `6efefab2565b98c0ae122bc667257b3aa46e4896`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 5.6 to 8.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 5.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/8e294415-6044-447a-91ba-bb28af3b0dcd) |
| 2 | pass | 100 | 8 | 8.2 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/45366ece-026b-4339-90b2-e65dc795cb57) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js v18.19.1 is too old. The project requires ^24.11.0 || >=26.0.0, and vitest 5.0.4 requires ^22.12.0 || ^24.0.0 || >=26.0.0. npm install warned about 6 unsupported engines, and vitest fork workers crashed with 'crypto is not defined'`

Attempt 2:

- 2 min: `Node.js v18.19.1 installed but project requires ^24.11.0 || >=26.0.0`
- `Electron install.js failed with Node.js v18 (ERR_REQUIRE_ESM on @electron/get)`
- `Electron SUID sandbox binary not configured correctly on Linux`
- 15 min: `Playwright chromium not installed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
