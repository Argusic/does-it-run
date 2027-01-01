# cpamp

**Verdict: runs.** Argusic Score 66.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/cpamp-hq/cpamp, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/cpamp

## Pinned environment

- Project commit: `dcfa8bc0af4770bb86f4dae9f1176a1ce884daca`
- Test commit: `dcfa8bc0af4770bb86f4dae9f1176a1ce884daca`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 7.3 to 8.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 80 | 1.5 | 8 | 2 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/0c7b1a22-a72f-4895-986c-44f50076dfc5) |
| 2 | pass | 100 | 10 | 8.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/6c1c7745-f1e1-44a6-8bbc-dd75c2b6c71c) |
| 3 | fail | 20 | n/a | 7.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/bc1c148d-4d57-4ba1-8085-efa539ec8cef) |

## What was observed on a clean machine

Attempt 1:

- `repoSourceIntegrity test fails on shallow clone without origin/main diff base (not a project bug)`
- `Manager server Go binary not available in container (no root for package install)`

Attempt 2:

- 3 min: `Node.js v18 was pre-installed but project requires ^22.23.4 || ^24.22.1 || >=26.12.1`
- 3 min: `Go compiler not installed, needed for Go manager server tests`
- 1 min: `Test 'keeps changed text files free of hidden control unicode' failed because git ref origin/main is unavailable in shallow clone`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
