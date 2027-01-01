# copyparty

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/9001/copyparty, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/copyparty

## Pinned environment

- Project commit: `1a87dc32187557e2ddacfb1ee424425a601b8588`
- Test commit: `1a87dc32187557e2ddacfb1ee424425a601b8588`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 1.8 to 2.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.25 | 2.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/e0ca210b-d71d-4234-a516-c423422a6c47) |
| 2 | pass | 100 | 0.5 | 1.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/9572c0ee-211d-4666-ad67-d91b26ab2954) |
| 3 | pass | 100 | 0.5 | 2.7 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/9ba291d2-0d2c-47a1-acb9-3fcb77b390a7) |

## What was observed on a clean machine

Attempt 3:

- 0.3 min: `externally-managed-environment (Debian PEP 668)`
- `missing webdeps (dev mode UI assets not built)`
- `setlocale en_US.UTF-8 failed`
- `cfssl not found for TLS cert generation`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
