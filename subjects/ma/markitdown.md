# markitdown

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/microsoft/markitdown, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/markitdown

## Pinned environment

- Project commit: `3ad018d01cdd2227f8e0942c18b199df547503b5`
- Test commit: `3ad018d01cdd2227f8e0942c18b199df547503b5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 22 to 22 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 31 | 22 | 1 | 1 | standard | reviewed on 2027-01-01 | [run](https://argusic.com/run/2a6b74ad-447a-4e9b-ba29-74ea69f2f561) |

## What was observed on a clean machine

Attempt 1:

- `onnxruntime prints 'pthread_setaffinity_np failed' errors for CPU thread affinity in containerized environment (no root). This is cosmetic and non-blocking.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
