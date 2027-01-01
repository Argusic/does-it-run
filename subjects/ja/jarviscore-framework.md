# jarviscore-framework

**Verdict: runs with mocks.** Argusic Score 86 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Prescott-Data/jarviscore-framework, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/jarviscore-framework

## Pinned environment

- Project commit: `e611c5b25c69dc2ba34c7b1bbe27c02249d82ec7`
- Test commit: `e611c5b25c69dc2ba34c7b1bbe27c02249d82ec7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 2; wall time 21.9 to 44.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 12 | 44.5 | 0 | 0 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/9889d532-5675-4d0e-bed9-7bce3c224dfd) |
| 2 | fail | 80 | 22 | 21.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/37e9211e-88e1-4bbe-ba1a-c9c1e232954a) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
