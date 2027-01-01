# xyops

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/pixlcore/xyops, licensed BSD-3-Clause, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/xyops

## Pinned environment

- Project commit: `6cdcd0911b164673576dcdcbf8b30365f126e57f`
- Test commit: `6cdcd0911b164673576dcdcbf8b30365f126e57f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 5.4 to 7.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 7 | 7.1 | 2 | 2 | standard | reviewed on 2026-12-24 | [run](https://argusic.com/run/7aa543e3-509b-4a5f-abba-8a5750403393) |
| 2 | pass | 100 | 5 | 5.9 | 2 | 2 | standard | reviewed on 2026-12-24 | [run](https://argusic.com/run/9b6fcf11-305c-48b5-abbf-28e1902e3eec) |
| 3 | pass | 100 | 5 | 5.4 | 1 | 1 | standard | reviewed on 2026-12-24 | [run](https://argusic.com/run/95fa4ef4-b692-4296-a4f1-8d7018cf0d2c) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `System Node.js v18 is too old; project requires >=22.12.0`
- 2 min: `5 scheduler tests failed because default timezone is UTC but tests expect America/Los_Angeles`

Attempt 2:

- 1 min: `Node.js v18.19.1 installed; project requires >=22.12.0`
- 1 min: `5 scheduler tests failed because default timezone was UTC but test epochs expect America/Los_Angeles`

Attempt 3:

- 2 min: `5 scheduler tests failed because TZ was not set and container default is UTC, but test epochs were designed for America/Los_Angeles timezone`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
