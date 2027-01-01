# telegram-mcp

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/chigwell/telegram-mcp, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/telegram-mcp

## Pinned environment

- Project commit: `81ad14bd076d17babd8be2425965235b0c6b9e26`
- Test commit: `81ad14bd076d17babd8be2425965235b0c6b9e26`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 1.8 to 3.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 2 | 3.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/6c35d1a6-32d1-44be-974f-7b977a963f93) |
| 2 | pass with mocks | 92 | 1 | 1.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/7c10ad84-0dd7-4d1c-bd39-d93164cbc6ed) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
