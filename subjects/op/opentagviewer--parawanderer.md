# OpenTagViewer

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/parawanderer/OpenTagViewer, licensed MIT, written in Java.

Evidence and recordings: https://argusic.com/run/3ca52f8f-32de-478e-84b7-eb457d3b66b8

## Pinned environment

- Project commit: `335b2589ea2c997522599de5a79ef14622ed6115`
- Test commit: `335b2589ea2c997522599de5a79ef14622ed6115`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 9.1 to 13.4 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 10.5 | 9.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/3ca52f8f-32de-478e-84b7-eb457d3b66b8) |
| 2 | pass with mocks | 92 | 18 | 13.4 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/3f7f8bd2-dfdf-4024-a215-cdc16564229d) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `No JDK or Java SDK in container`
- 6 min: `No Android SDK`
- 1 min: `No uv package manager in PATH`
- 3 min: `Python test deps not installed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
