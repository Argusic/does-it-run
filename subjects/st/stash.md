# stash

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Fergana-Labs/stash, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/stash

## Pinned environment

- Project commit: `57ec4b0549738a4997062c6e85394c7e6b734139`
- Test commit: `57ec4b0549738a4997062c6e85394c7e6b734139`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 18.2 to 24.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 25 | 24.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/ad519f75-4821-4ecb-b7ca-da5b7a7565cc) |
| 2 | pass | 100 | 18 | 18.2 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/fed0e597-09da-4a2e-a737-c35c6a8c10cb) |

## What was observed on a clean machine

Attempt 1:

- 10 min: `PostgreSQL 16 not installed; required for backend tests`
- 5 min: `Node 18 too old for frontend (vitest/rolldown need Node 22)`

Attempt 2:

- 1 min: `No uv Python package manager installed`
- 1 min: `CLI tests: PackageNotFoundError for stashai`
- 8 min: `Backend tests: no Postgres database running, no vector extension`
- 4 min: `Frontend tests: Node v18 incompatible with vitest 4.x (needs styleText from node:util, Node 20+)`
- 1 min: `www tests: same Node v18 incompatibility`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
