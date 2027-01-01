# node-crawler

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/bda-research/node-crawler, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/node-crawler

## Pinned environment

- Project commit: `29d547e3423821088968cf44a784ebd68bde86d3`
- Test commit: `29d547e3423821088968cf44a784ebd68bde86d3`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 3; wall time 2.8 to 53.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 15 | 3.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/ef6485a3-5c10-4742-ae19-9049ce2a38b1) |
| 2 | pass with mocks | 92 | 3 | 53.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/c670628c-9f28-419c-a47c-acad471b2943) |
| 3 | pass with mocks | 92 | 5.2 | 2.8 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/fd31b488-a9ed-4ef4-9a1f-59fe137909f3) |

## What was observed on a clean machine

Attempt 1:

- 15 min: `System Node.js is v18.19.1 but package requires >=22. npm install emitted EBADENGINE warnings on many dependencies.`

Attempt 2:

- 3 min: `system Node v18.19.1 < engines >=22; npm install/build unusable`
- 50 min: `4 HTTP/2 tests hit nghttp2.org which returns 502 (external outage; even curl got 502)`

Attempt 3:

- 3 min: `Node.js v18 system-installed but project requires >=22`
- 1 min: `npm install with Node 18 produced engine warnings for ava, yargs, and write-file-atomic`
- `3 HTTP/2 tests (http2Response.js) and 1 HTTP/2 error handling test (http2ErrorHanding.js) fail because nghttp2.org returns 502`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
