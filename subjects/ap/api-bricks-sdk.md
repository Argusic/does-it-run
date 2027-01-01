# api-bricks-sdk

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/api-bricks/api-bricks-sdk, licensed MIT, written in Java.

Evidence and recordings: https://argusic.com/subject/api-bricks-sdk

## Pinned environment

- Project commit: `a9c38f1107865e7d78961c3f1278938fa3ec1b9f`
- Test commit: `a9c38f1107865e7d78961c3f1278938fa3ec1b9f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 5.1 to 7.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 5 | 5.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/2074aee5-52c1-4857-a4d3-839dc273e7a9) |
| 2 | pass with mocks | 92 | 7.2 | 7.4 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/e6adc781-ab8a-4ad3-a8d2-deccc4bf280c) |

## What was observed on a clean machine

Attempt 2:

- 0.3 min: `pip install failed: externally-managed-environment (PEP 668) on Ubuntu 24.04`
- 0.3 min: `pytest~=4.6.7 requires imp module removed in Python 3.12`
- 0.3 min: `pytest-cov>=2.8.1 (v6.x) incompatible with pytest 7.4 hookimpl signature`
- 0.2 min: `Newer auto-generated SDKs missing pydantic dependency`
- 0.1 min: `typing_extensions version conflict: openapi-client requires ~=4.3.0, pydantic requires >=4.16.0`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
