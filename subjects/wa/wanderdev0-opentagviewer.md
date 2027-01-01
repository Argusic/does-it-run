# wanderdev0/OpenTagViewer

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/wanderdev0/OpenTagViewer, licensed MIT, written in Java.

Evidence and recordings: https://argusic.com/subject/wanderdev0-opentagviewer

## Pinned environment

- Project commit: `ea8b08d9f7f0e25da2b18be5ff26a79e8387ee85`
- Test commit: `ea8b08d9f7f0e25da2b18be5ff26a79e8387ee85`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 11 to 14.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 14 | 14.9 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/30dda7fa-c08d-4518-a2ec-7fcce75ee255) |
| 2 | pass with mocks | 92 | 10 | 11 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/05852503-5dbc-4078-8041-ddfb4a57e5fc) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `No JDK found in container`
- 4 min: `No Android SDK found`
- 1 min: `Desktop exporter tests failed: machoadi missing from test venv`

Attempt 2:

- 1 min: `Exporter tests failed: ModuleNotFoundError: No module named 'machoadi'`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
