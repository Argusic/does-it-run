# digcrawl

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/originaleric/digcrawl, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/digcrawl

## Pinned environment

- Project commit: `6701624234e2493ca15ea5c88a35278612d072df`
- Test commit: `6701624234e2493ca15ea5c88a35278612d072df`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 5.8 to 9.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 9.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/0368eb2d-0189-46e1-a52b-21136d7d3618) |
| 2 | pass | 100 | 6 | 5.8 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/ba5c3426-691a-4ee8-8bf9-dd78c5aceefe) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `Go 1.26 was not installed in the container`
- 1 min: `Node.js was v18.19.1 but go.mod requires 20.19+`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
