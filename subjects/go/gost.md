# gost

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/go-gost/gost, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/gost

## Pinned environment

- Project commit: `e9fab9587288b82ce8a1a9b8f07326f41b155935`
- Test commit: `e9fab9587288b82ce8a1a9b8f07326f41b155935`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 4.6 to 7.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 7.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/54c33aa0-a401-4495-8d66-cfd175fa646e) |
| 2 | pass | 100 | 4 | 4.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/c3ccc69a-d88e-4e0e-94ee-f0654f05407a) |
| 3 | pass | 100 | 2 | 4.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/32607e3d-37e5-4178-adfb-2e7c3d787459) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go compiler not installed (go: not found)`

Attempt 3:

- 2 min: `Go not pre-installed, had to download Go 1.23.4 which auto-fetched go1.26.3 toolchain`
- 1 min: `E2E tests use testcontainers and require Docker, not available`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
