# CineFlow

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/incldue/CineFlow, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/cineflow

## Pinned environment

- Project commit: `f3d2ab96182a77ff51ec783d96f00f2a265cabdc`
- Test commit: `f3d2ab96182a77ff51ec783d96f00f2a265cabdc`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 2; wall time 6.7 to 18.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 6.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/7618e6cb-69f3-4dbb-b738-320639abe5d4) |
| 2 | pass | 100 | 0.5 | 18.9 | 3 | 3 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/93fe0077-1875-49db-b796-0963705cf64d) |

## What was observed on a clean machine

Attempt 2:

- 3 min: `Missing scripts/run-tests.cjs (referenced by npm test but not in the repo)`
- 1 min: `chrome-sandbox SUID permissions prevent Electron from launching without --no-sandbox`
- `TMDB credential missing , no real API key`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
