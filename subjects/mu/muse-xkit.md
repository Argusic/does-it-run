# muse-xkit

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Jonnyhlkw/muse-xkit, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/muse-xkit

## Pinned environment

- Project commit: `61d4a4b812e82422567a9c8662be8ae6f98fa61c`
- Test commit: `61d4a4b812e82422567a9c8662be8ae6f98fa61c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 1.1 to 1.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.1 | 1.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/faaa0d27-c5dc-4d78-88e7-4bc776ec4b42) |
| 2 | pass | 100 | 12 | 1.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/3f9f69f3-7173-4baf-8d45-95deee5c0221) |

## What was observed on a clean machine

Attempt 2:

- 0.5 min: `pip install failed due to externally-managed-environment (PEP 668)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
