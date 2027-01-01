# varmq

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/goptics/varmq, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/varmq

## Pinned environment

- Project commit: `1f9d9b588f7361d7520299657dface0ea14f46a6`
- Test commit: `1f9d9b588f7361d7520299657dface0ea14f46a6`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 1.6 to 2.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1.2 | 2.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/2b086fb0-1fa7-4a7e-b939-c25cbd4b9366) |
| 2 | pass | 100 | 2 | 1.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/a437667b-d7d0-4cd4-9935-9f1115fa006d) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `Go not installed in environment`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
