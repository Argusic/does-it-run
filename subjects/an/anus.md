# ANUS

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/anus-dev/ANUS, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/anus

## Pinned environment

- Project commit: `44ba40854fbf0c1e9c7898c4cafb45fcd192a795`
- Test commit: `44ba40854fbf0c1e9c7898c4cafb45fcd192a795`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 0.8 to 8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 2.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/cee5448d-b0ad-44e2-865e-61cf8adfe71f) |
| 2 | pass | 100 | 2.5 | 0.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/229ae691-c150-48b0-94c1-20ef0621527e) |
| 3 | fail | 20 | n/a | 8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/8db71e6c-7cc4-469d-a985-410a5590b3b3) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `System Node.js was v18.19.1, project requires >=22.19.0`

Attempt 2:

- 1.5 min: `Node.js 18.19.1 in container but project requires Node.js >=22.19.0`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
