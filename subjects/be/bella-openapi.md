# bella-openapi

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/LianjiaTech/bella-openapi, licensed MIT, written in Java.

Evidence and recordings: https://argusic.com/subject/bella-openapi

## Pinned environment

- Project commit: `44a2e1e947f7a3be4b557fd368e97bd4bc3b4b3b`
- Test commit: `44a2e1e947f7a3be4b557fd368e97bd4bc3b4b3b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 7.2 to 26.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 25 | 26.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/858e5f6e-d774-4eaa-a1df-c5a652629a7c) |
| 2 | pass with mocks | 92 | 0.5 | 7.2 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/9ce49c55-1e27-4fef-93ff-a4584078c484) |

## What was observed on a clean machine

Attempt 1:

- 12 min: `Docker not available - no root access; installed JDK 8, Maven, Redis (compiled), MySQL (binary tarball) manually`
- `Frontend: 11/118 test assertions fail due to message format mismatches and missing DOM text`
- `Backend: 3 EndpointTest integration tests fail with 401 'Async not started' due to auth chain failure with seeded test key`

Attempt 2:

- 0.5 min: `store.test.ts performance threshold too tight for CI`
- 0.5 min: `store.test.ts expects 'streaming' but code set 'connecting'`
- 0.5 min: `chatInput tests missing modelFeatures for upload menus`
- 0.2 min: `test expects empty textarea but component extracts text from arrays`
- 0.3 min: `fileUpload test console.warn expected string missing filename`
- 0.5 min: `mock file creation allocated huge strings (60MB) causing slowdown`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
