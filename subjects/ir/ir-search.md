# ir-search

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/djfksjd/ir-search, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/ir-search

## Pinned environment

- Project commit: `9ef913a40f3a06bbd08715078b947c60c0666fe0`
- Test commit: `9ef913a40f3a06bbd08715078b947c60c0666fe0`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 0.8 to 3.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1 | 3.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/4e59104f-27ea-4d94-8d1f-408616067b49) |
| 2 | pass with mocks | 92 | 2 | 0.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/8bc06ec3-bb77-4b81-8642-d882d426ff18) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `pip3 install 'curl_cffi>=0.15' failed with 'externally-managed-environment' (PEP 668) on the container's system Python; install.sh hit the same non-fatal error`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
