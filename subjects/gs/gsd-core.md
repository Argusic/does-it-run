# gsd-core

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/open-gsd/gsd-core, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/gsd-core

## Pinned environment

- Project commit: `84ed9b843d9c383e46144931328676fef929a34c`
- Test commit: `84ed9b843d9c383e46144931328676fef929a34c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 35.2 to 87 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 35 | 35.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/72f296f8-28b5-4b08-945f-233ac5f70b10) |
| 2 | pass | 100 | 53 | 86.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/efaeefeb-d57d-4265-a97a-2d96256e351f) |
| 3 | timeout | none | n/a | 87 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/3dee0d31-a903-423c-9711-56d65d7ec0e8) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `System Node.js v18.19.1 did not meet requirement Node >=24.0.0`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
