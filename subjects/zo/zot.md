# zot

**Verdict: runs with mocks.** Argusic Score 87 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/patriceckhart/zot, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/zot

## Pinned environment

- Project commit: `f2fef94e4d0f93fefeda13562ac61cd352f5a4d2`
- Test commit: `f2fef94e4d0f93fefeda13562ac61cd352f5a4d2`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 13.6 to 21.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 7 | 21.5 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/dd5bb80f-d44a-4f25-9a95-2592b3ad235e) |
| 2 | pass with mocks | 82 | 5.5 | 13.6 | 4 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/d5157c88-857c-44fe-84d4-1d47a8ca1611) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go toolchain missing in container (no root to apt-install)`

Attempt 2:

- 0.5 min: `Go 1.25.0 not installed in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
