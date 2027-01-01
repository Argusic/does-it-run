# hikvision-client

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/MissiaL/hikvision-client, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/hikvision-client

## Pinned environment

- Project commit: `2c38fd5e63f53e9e3dcab8a4d47878cc5405a62d`
- Test commit: `2c38fd5e63f53e9e3dcab8a4d47878cc5405a62d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 0.9 to 2.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.5 | 2.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/6a3f2eb5-8bcc-4748-aa48-71e6b3813372) |
| 2 | pass with mocks | 92 | 0.17 | 0.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/76d8df78-5743-48ef-9b6d-2b1328793729) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
