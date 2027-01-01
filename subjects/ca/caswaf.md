# caswaf

**Verdict: runs with mocks.** Argusic Score 56 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/caswaf/caswaf, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/caswaf

## Pinned environment

- Project commit: `132130882f6f35b59e1c517fe694a627c8e32c44`
- Test commit: `132130882f6f35b59e1c517fe694a627c8e32c44`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 2; wall time 12.8 to 13.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 13 | 13.3 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/b7b5d94b-44a9-46a8-a57c-e9c37db56db8) |
| 2 | fail | 20 | n/a | 12.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/38462bd8-1217-49b4-9621-777bedc4b16e) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `lsof not found in container - process.go used lsof to find port PIDs and panicked`
- 2 min: `SQLite CREATE DATABASE syntax error - ormer.go CreateDatabase() used MySQL-only CREATE DATABASE IF NOT EXISTS`
- 3 min: `Go 1.20.12 not installed in container`
- 1 min: `yarn not installed in container`
- 1 min: `Casdoor not available - background goroutines try to connect on startup`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
