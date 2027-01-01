# id-document-verification-api-python

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/veristack-ai/id-document-verification-api-python, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/id-document-verification-api-python

## Pinned environment

- Project commit: `ea9520301329126fe49801c59b5282c4336eb8c1`
- Test commit: `ea9520301329126fe49801c59b5282c4336eb8c1`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 1; wall time 2.7 to 2.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 2.5 | 2.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/f1b5179c-e1fd-4b50-9827-028974d3a229) |

## What was observed on a clean machine

Attempt 1:

- 0.2 min: `system python3 is externally managed; pip refused direct install`
- 0.1 min: `mock server imageQuality.checks values were dicts ({result:1}) not numbers (1), causing TypeError in parse.py line 101`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
