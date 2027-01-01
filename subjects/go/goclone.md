# goclone

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/goclone-dev/goclone, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/goclone

## Pinned environment

- Project commit: `1fcaa12f76dc1af09422470d550fed82f3cc7e9d`
- Test commit: `1fcaa12f76dc1af09422470d550fed82f3cc7e9d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.6 to 10.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 10.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/510088ba-2161-48aa-bd39-5983ce047f28) |
| 2 | pass | 100 | 3 | 2.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/a18f3d3b-72e6-4192-8619-2c4a9b2e2537) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `Go compiler (go) not installed on system; required to build goclone`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
