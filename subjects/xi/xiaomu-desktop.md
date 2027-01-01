# xiaomu-desktop

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/arixbit/xiaomu-desktop, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/xiaomu-desktop

## Pinned environment

- Project commit: `551790ad4577f9999464f8bf6c67e2feabda0cd0`
- Test commit: `551790ad4577f9999464f8bf6c67e2feabda0cd0`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 15.3 to 17.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 15 | 15.3 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/bf9b27da-d2f7-4d06-8bcf-8357eae1df94) |
| 2 | pass with mocks | 92 | 18 | 17.7 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/da4e345c-6a18-4398-b800-9c55d8b0baf4) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Go 1.27.4+ not pre-installed in container (Ubuntu 24.04 has 1.22)`
- 1 min: `cmd/xiaomu tests timed out at 60s default`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
