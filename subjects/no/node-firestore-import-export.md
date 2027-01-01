# node-firestore-import-export

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/jloosli/node-firestore-import-export, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/node-firestore-import-export

## Pinned environment

- Project commit: `58db1841731d99ea95255e3f05be28f0a8daa0c7`
- Test commit: `58db1841731d99ea95255e3f05be28f0a8daa0c7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 1.9 to 26.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 30 | 26.4 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/b96de935-6cad-4ca9-aca0-f4a405d230e2) |
| 2 | pass with mocks | 92 | 2 | 1.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/c98a3266-ad53-42b1-a050-3ca45e4b0ac8) |

## What was observed on a clean machine

Attempt 1:

- 10 min: `npm install's prepare script failed: 'snyk protect' returned 'Authentication failed. Please check the API token on https://snyk.io'`
- 8 min: `Firestore emulator would not start: Java not installed in container`

Attempt 2:

- `npm prepare script -> snyk protect fails: Authentication failed. Please check the API token on https://snyk.io`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
