# TokenEconomizer

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/microsoft/TokenEconomizer, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/tokeneconomizer

## Pinned environment

- Project commit: `c53a4a6dcdebaeb9df6fcaa5c7026f0401cd8f23`
- Test commit: `c53a4a6dcdebaeb9df6fcaa5c7026f0401cd8f23`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 1.5 to 6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.3 | 6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/537b5af8-cbe7-40c4-ae44-ffa39404f893) |
| 2 | pass | 100 | 0.3 | 1.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/128d44fc-5f77-4f9d-aa79-bd9311baab03) |
| 3 | pass | 100 | 3 | 2.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/74ca6be8-eb58-4165-925c-d281cac565cb) |

## What was observed on a clean machine

Attempt 3:

- 1 min: `System Python environment is externally managed (PEP 668), blocking pip install`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
