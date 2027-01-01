# nonecap-py

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/nonecap/nonecap-py, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/nonecap-py

## Pinned environment

- Project commit: `db5c9cd3064fa66b993ae55477bbb3f351fe4f8f`
- Test commit: `db5c9cd3064fa66b993ae55477bbb3f351fe4f8f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 1 to 1.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.4 | 1.4 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/992a3c5f-a176-455f-931f-4504aacd6f0c) |
| 2 | pass with mocks | 92 | 0.5 | 1 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/15df35a9-b5e2-49f0-9c1a-8578168dcb7e) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
