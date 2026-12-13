# ai-job-search

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ai-job-search-dev/ai-job-search, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/run/33c005b8-e5ec-41f4-8de4-cd3e2b291865

## Pinned environment

- Project commit: `e16acee3abdaae57f8026789338a3c6eebf4608b`
- Test commit: `e16acee3abdaae57f8026789338a3c6eebf4608b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 6.7 to 14.1 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 25 | 14.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/33c005b8-e5ec-41f4-8de4-cd3e2b291865) |
| 2 | pass with mocks | 92 | 3 | 6.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/46e2078a-afb9-4996-94be-03a931a8b5d7) |

## What was observed on a clean machine

Attempt 2:

- `bun install failed (no unzip)`
- `LaTeX (lualatex/xelatex) not available`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
