# MisakaNet

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Ikalus1988/MisakaNet, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/misakanet

## Pinned environment

- Project commit: `27bd09bdb11874a60325051941520a84cc6bae8f`
- Test commit: `27bd09bdb11874a60325051941520a84cc6bae8f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 16.2 to 16.2 minutes
- Methodology: version 1.4, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Run page |
|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 16.2 | 3 | 3 | [run](https://argusic.com/run/7b1eb92f-fc4f-46aa-83aa-f712f2287e3f) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `System-wide pip install blocked by PEP 668 (externally-managed-environment)`
- 2 min: `pytest not found in venv`
- 5 min: `Node v18.19.1 lacks top-level await in CJS and test runner features needed by some worker tests`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
