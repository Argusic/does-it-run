# GPTPortal

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Zaki-1052/GPTPortal, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/run/93e78292-eee4-4416-8b78-3e38248da289

## Pinned environment

- Project commit: `eb320cd2763afc7dcf0c290029fc499b43444666`
- Test commit: `eb320cd2763afc7dcf0c290029fc499b43444666`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 3.2 to 7.4 minutes
- Methodology: version 1.7, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0 | 7.4 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/93e78292-eee4-4416-8b78-3e38248da289) |
| 2 | pass with mocks | 92 | 0.5 | 3.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/7886f230-bc3d-40c7-b9ee-51ef378f9c5e) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `113 models not assigned to any category in models.json`

Attempt 2:

- 0.5 min: `Smoke test failed: 113 models not in any category, 3 retired model IDs present`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
