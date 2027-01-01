# webrouter

**Verdict: runs.** Argusic Score 90 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Nimbleway/webrouter, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/webrouter

## Pinned environment

- Project commit: `8aece98399eef6ef661d9e8230bd60abdcf20ab0`
- Test commit: `8aece98399eef6ef661d9e8230bd60abdcf20ab0`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 2; wall time 20 to 23.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 80 | 3 | 23.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/8f5d34af-34e4-4710-999a-cceeb7d588b8) |
| 2 | pass | 100 | 10 | 20 | 4 | 4 | standard | reviewed on 2026-12-31 | [run](https://argusic.com/run/eb028810-5b83-4b69-a9ad-595085c2b1da) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `test_live_keyless_extract_answers_without_a_credential: Tavily keyless tier rate limited our container IP (429)`

Attempt 2:

- 0.5 min: `Externally managed Python blocked pip install`
- 0.5 min: `Missing test deps: requests, sqlalchemy, redis`
- 3 min: `3 captcha download tests failed due to cache dir permissions (world-writable group bit)`
- 0.5 min: `19 SealQA eval tests failed: pyarrow not installed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
