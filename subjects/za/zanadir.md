# zanadir

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/MustacheCase/zanadir, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/zanadir

## Pinned environment

- Project commit: `c7f030b664d24ef4364f14d760ba21228e63706e`
- Test commit: `c7f030b664d24ef4364f14d760ba21228e63706e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.1 to 4.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 4.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/ee4716a8-da89-41de-9ab5-9ee9617b62e5) |
| 2 | pass | 100 | 1 | 2.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/fb731306-a6e8-46f0-b1df-50db374a9b3a) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go compiler not pre-installed (go1.26.0 required by go.mod)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
