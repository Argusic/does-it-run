# django

**Verdict: runs.** Argusic Score 93.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/django/django, licensed BSD-3-Clause, written in Python.

Evidence and recordings: https://argusic.com/subject/django

## Pinned environment

- Project commit: `6826994b54ae1bda423839601b630dcb849cf749`
- Test commit: `6826994b54ae1bda423839601b630dcb849cf749`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 3.4 to 3.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 93.33 | 0.1 | 3.4 | 3 | 2 | standard | reviewed on 2027-01-01 | [run](https://argusic.com/run/caf2a290-373b-4c09-acbe-956dd8f58615) |

## What was observed on a clean machine

Attempt 1:

- 0.1 min: `pip install failed due to externally-managed-environment (PEP 668)`
- 0.03 min: `parallel test runner hit TypeError: cannot pickle 'traceback' object`
- `2 test_strip_tags tests fail on extremely long malformed HTML (pre-existing, not an install issue)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
