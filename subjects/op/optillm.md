# optillm

**Verdict: runs.** Argusic Score 70.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/algorithmicsuperintelligence/optillm, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/optillm

## Pinned environment

- Project commit: `eaf171aa6da5682ba1014ef342556f40247f5b35`
- Test commit: `eaf171aa6da5682ba1014ef342556f40247f5b35`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run, run with mocked services
- Valid runs: 3; wall time 21.2 to 31.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 31.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/9dfc0a6c-e751-42b7-be61-d411dde58f59) |
| 2 | pass | 100 | 18.5 | 22.3 | 2 | 2 | standard | reviewed on 2026-12-27 | [run](https://argusic.com/run/1c63620f-e508-474e-a701-ffdba81ed444) |
| 3 | pass with mocks | 92 | 11 | 21.2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/b8bfac4b-04b6-4a97-8363-117410616a52) |

## What was observed on a clean machine

Attempt 2:

- 2.5 min: `mcp v2.2.0 missing mcp.client.websocket module`
- 0.5 min: `test_batching.py, test_reasoning_tokens.py can't find test_utils`

Attempt 3:

- 1 min: `mcp>=2 (mcp.client.websocket removed in v2) - plugin import failed`
- `9 API tests need running server - connect to localhost:8000, timeout on inference with small model`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
