# adk-web

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/google/adk-web, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/adk-web

## Pinned environment

- Project commit: `4b7d11542b2a5540213d0578d733fae86505c024`
- Test commit: `4b7d11542b2a5540213d0578d733fae86505c024`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4.8 to 7.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 4.8 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/41379950-6945-4d6e-a571-96c3a558bc6b) |
| 2 | pass | 100 | 4 | 7.1 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/a001eafe-e275-4557-945c-fb94989cac7f) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js v18.19.1 is too old for Angular CLI v21 (requires >= v20.19)`
- 2 min: `No Chrome/Chromium browser installed for Karma tests`

Attempt 2:

- 2 min: `Node.js v18 too old for Angular 21 CLI (needs 20.19+)`
- 3 min: `No system Chrome/Chromium binary for Karma tests`
- 1 min: `Angular CLI not installed globally (no root)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
