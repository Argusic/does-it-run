# skylos

**Verdict: runs.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/duriantaco/skylos, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/skylos

## Pinned environment

- Project commit: `8ce660edc3db220f198f7f59d1c71b374d2fd1bf`
- Test commit: `8ce660edc3db220f198f7f59d1c71b374d2fd1bf`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 23 to 34.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1 | 23 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/098cc189-db8d-4182-95fe-d067feb318cd) |
| 2 | pass | 84 | 0.25 | 34.7 | 5 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/cc7bef03-c775-45a5-998f-2b182b4e0a04) |

## What was observed on a clean machine

Attempt 2:

- 0.25 min: `pip install failed: externally-managed-environment (PEP 668)`
- `13 Go workspace context tests fail: skylos-go binary not found`
- `1 review memory test fails: skylos cloud sign-in required`
- `1 quality benchmark test fails: 3 Go items unscored (no Go engine)`
- `1 security benchmark test fails: 41 Go items unscored (no Go engine)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
