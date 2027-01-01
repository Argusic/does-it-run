# ravenseat

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/vegardjorg/ravenseat, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/ravenseat

## Pinned environment

- Project commit: `70e9d2fb82f7495cedbf42809aa2f4c1de658251`
- Test commit: `70e9d2fb82f7495cedbf42809aa2f4c1de658251`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 2; wall time 21.7 to 87 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 21.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/7c520b92-5b4f-4910-a8ff-06132c8f4e0f) |
| 2 | timeout | none | n/a | 87 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/fc928289-c1a6-4735-8041-9f7a5d5221b3) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js v18 is installed but project requires >=20`
- 1 min: `hookFailure.test.ts fails: expects 'ES module scope' in error message but Node 20 says 'require() of ES Module'`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
