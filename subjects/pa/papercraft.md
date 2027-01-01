# papercraft

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/xikhar/papercraft, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/papercraft

## Pinned environment

- Project commit: `30e9aaff8aa244e2237f3ea8921952dcd2e8cda8`
- Test commit: `30e9aaff8aa244e2237f3ea8921952dcd2e8cda8`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 10.9 to 14.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 10.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/fca88b63-3863-4c8a-ad47-826062ef588f) |
| 2 | pass | 100 | 2 | 11 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/aa70bafb-a9f3-4b6f-b239-409551f7a99e) |
| 3 | pass | 100 | 5 | 14.7 | 3 | 3 | standard | reviewed on 2026-12-26 | [run](https://argusic.com/run/72fde6f6-a273-49b7-a25d-dbc721054f7e) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `Node.js .js files need package.json with "type": "module" to use ESM exports`

Attempt 2:

- 1 min: `Python packages could not be installed system-wide due to externally-managed-environment (PEP 668)`
- 1 min: `Node.js ESM import error: .mjs test imports .js files with export syntax, but Node treats .js as CommonJS without a package.json`
- 2 min: `Playwright Chromium browser not installed`

Attempt 3:

- 1 min: `package.json with "type": "module" missing, causing ES module SyntaxError on node tests`
- 2 min: `system python is externally managed, pip install --user fails`
- 2 min: `playwright chromium not installed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
