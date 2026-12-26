# GPTPortal

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Zara-1052/GPTPortal, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/run/5df478e5-dbb4-4b59-96d4-74aebced8b28

## Pinned environment

- Project commit: `eb320cd2763afc7dcf0c290029fc499b43444666`
- Test commit: `eb320cd2763afc7dcf0c290029fc499b43444666`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 1.7 to 2.5 minutes
- Methodology: version 1.7, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.5 | 2.5 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/5df478e5-dbb4-4b59-96d4-74aebced8b28) |
| 2 | pass with mocks | 92 | 0 | 1.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/c42129be-5aaa-49de-b337-24e095f9c06c) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Smoke test failed: 113 models not assigned to any category`

Attempt 2:

- 5 min: `113 orphan models in models.json not in any category; 3 retired model IDs present`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
