# agy-powertools

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/WhiteBr1ck/agy-powertools, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/agy-powertools

## Pinned environment

- Project commit: `d41821a0fe77b499213ebafa20b1a32bf8db1058`
- Test commit: `d41821a0fe77b499213ebafa20b1a32bf8db1058`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 1.7 to 14.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 2.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/c7547095-1c94-4a77-972d-68b17449444a) |
| 2 | pass with mocks | 92 | 15 | 14.9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/9a378684-d7b4-4367-a2ab-910a1a1583f5) |
| 3 | pass | 100 | 2.5 | 1.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/f258c9d2-57ef-40e1-ae19-38469ae74254) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `System Node.js v18.19.1 is below the required >=22.13`

Attempt 2:

- 15 min: `Node.js v18.19.1 in container, project requires >=22.13. 6 test files (analytics, session, session-parser, ssh-account, ssh-remote, usage-sync) hard-import node:sqlite which doesn't exist on Node 18`
- 10 min: `53 tests fail on Node 18 without polyfills; after polyfills 33 remain broken due to Node 18 vs 22 behavioral differences (MockTimers API, ReadableStream Controller, Promise timing) and environment limits (no SSH server, no proxy, no WAL fil`

Attempt 3:

- 0.5 min: `Node.js version 18.19.1 is below the required >=22.13`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
