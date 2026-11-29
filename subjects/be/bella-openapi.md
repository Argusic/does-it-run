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
- Valid runs: 1; wall time 26.9 to 26.9 minutes
- Methodology: version 1.4, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Run page |
|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 25 | 26.9 | 3 | 3 | [run](https://argusic.com/run/858e5f6e-d774-4eaa-a1df-c5a652629a7c) |

## What was observed on a clean machine

Attempt 1:

- 12 min: `Docker not available - no root access; installed JDK 8, Maven, Redis (compiled), MySQL (binary tarball) manually`
- `Frontend: 11/118 test assertions fail due to message format mismatches and missing DOM text`
- `Backend: 3 EndpointTest integration tests fail with 401 'Async not started' due to auth chain failure with seeded test key`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
