# gpt-image-canvas

**Verdict: runs with mocks.** Argusic Score 86 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/mrslimslim/gpt-image-canvas, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/gpt-image-canvas

## Pinned environment

- Project commit: `e28742dad58ee0a06d82a04627fd72abfbeb13d2`
- Test commit: `e28742dad58ee0a06d82a04627fd72abfbeb13d2`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, run with mocked services
- Valid runs: 2; wall time 3.6 to 5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 80 | 12 | 5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/d8d25e0d-d4ea-4810-a398-e3a7d32ae455) |
| 2 | pass with mocks | 92 | 2 | 3.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/25d152a5-b647-46b0-83c3-0cf0af46f20f) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Port 8787 and 5173 were already in use from a prior launch attempt (EADDRINUSE)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
