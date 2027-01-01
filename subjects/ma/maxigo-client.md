# maxigo-client

**Verdict: runs with mocks.** Argusic Score 56 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/maxigo-web/maxigo-client, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/maxigo-client

## Pinned environment

- Project commit: `574e90e93ac6661a0a26e8409bd8feb068899a3b`
- Test commit: `574e90e93ac6661a0a26e8409bd8feb068899a3b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 2; wall time 1.4 to 1.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 2 | 1.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/9c42cac9-c3b8-417b-89b4-7464dead8a14) |
| 2 | fail | 20 | n/a | 1.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f0d99047-39ed-42ef-b87e-16878eb39756) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
