# gezhi-sheets

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/beiwocaishijia/gezhi-sheets, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/gezhi-sheets

## Pinned environment

- Project commit: `3aff8e416c823f9e6f3eeb25ca83e4b5677e1435`
- Test commit: `3aff8e416c823f9e6f3eeb25ca83e4b5677e1435`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 2; wall time 2.9 to 5.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 6 | 5.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/520dfd28-319d-41db-9018-0f36e9275113) |
| 2 | fail | 20 | n/a | 2.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f771b54f-f314-45e1-a7a0-04fb34d43c90) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js 18.19.1 pre-installed but project requires >=22.13.0`
- `cross-env not found on PATH when running test:component script`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
