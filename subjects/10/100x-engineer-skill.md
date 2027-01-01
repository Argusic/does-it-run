# 100x-engineer-skill

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/DeadInternetStudios/100x-engineer-skill, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/100x-engineer-skill

## Pinned environment

- Project commit: `c14a9a6d9400f3e09e4595332f3e416475c60837`
- Test commit: `c14a9a6d9400f3e09e4595332f3e416475c60837`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 6.1 to 43.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 43.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/f7a0e9eb-f87b-4fff-b677-8934e2c3ceb6) |
| 2 | pass | 100 | 1 | 6.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/fcf35f14-dbe0-4a69-b4b0-1e586e20bd45) |
| 3 | pass | 100 | 2 | 11.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/bac5560e-1d7e-423c-b783-a068a7157b2b) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js 18 installed, project needs >=22`
- 2 min: `Node.js 22 emits 'ExperimentalWarning: Importing JSON modules' on stderr, causing 2 test failures`

Attempt 2:

- 1 min: `Node.js version 18 present, project requires >= 22`

Attempt 3:

- 2 min: `System Node.js is v18.19.1 but the project requires >=22`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
