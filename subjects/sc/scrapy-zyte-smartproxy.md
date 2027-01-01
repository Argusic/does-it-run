# scrapy-zyte-smartproxy

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/scrapy-plugins/scrapy-zyte-smartproxy, licensed BSD-3-Clause, written in Python.

Evidence and recordings: https://argusic.com/subject/scrapy-zyte-smartproxy

## Pinned environment

- Project commit: `debd4445343d0c3a1eba9fa0ce269613bb3b9d5c`
- Test commit: `debd4445343d0c3a1eba9fa0ce269613bb3b9d5c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 1.2 to 3.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 1.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/eb6f39bb-29a4-419f-b139-a0d4d03170a1) |
| 2 | pass | 100 | 2 | 3.9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/1664ae5a-7db4-4514-b700-49eabaa69db7) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `externally-managed-environment (PEP 668) prevents system-wide pip install`
- 3 min: `4 test_request_headers tests failed on Zyte API → SPM header translation: Scrapy preserved the lowercase byte keys from the translation dict but the tests expected mixed-case header names`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
