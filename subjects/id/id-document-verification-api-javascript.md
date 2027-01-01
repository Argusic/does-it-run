# id-document-verification-api-javascript

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/veristack-ai/id-document-verification-api-javascript, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/id-document-verification-api-javascript

## Pinned environment

- Project commit: `4b57d604d645eb2c7e5f0c61b57bdbd81f7d88ea`
- Test commit: `4b57d604d645eb2c7e5f0c61b57bdbd81f7d88ea`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 1; wall time 3.2 to 3.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.23 | 3.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/ea1f926c-1855-4210-acfd-d7e5af3f8b23) |

## What was observed on a clean machine

Attempt 1:

- 0.2 min: `Node 18.19.1 does not export openAsBlob from node:fs (requires Node >=20)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
