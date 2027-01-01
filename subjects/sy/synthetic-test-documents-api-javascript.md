# synthetic-test-documents-api-javascript

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/veristack-ai/synthetic-test-documents-api-javascript, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/synthetic-test-documents-api-javascript

## Pinned environment

- Project commit: `36b93b53fad6f3436bcde0b42e9e850a068a6bd4`
- Test commit: `36b93b53fad6f3436bcde0b42e9e850a068a6bd4`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 1; wall time 3 to 3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.1 | 3 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/235abaa6-0345-4c2b-9652-5f0b2f5efbfd) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Node 18.19.1 available but project requires Node 20+. 'openAsBlob' from node:fs not available.`
- 15 min: `VERISTACK_API_KEY required by all examples; no real API key available`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
