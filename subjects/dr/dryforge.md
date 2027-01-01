# dryforge

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/prekuter/dryforge, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/dryforge

## Pinned environment

- Project commit: `904f25742c9e5a36b09753a7f5ea8c26801b0fa9`
- Test commit: `904f25742c9e5a36b09753a7f5ea8c26801b0fa9`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 1 to 2.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2.1 | 2.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/0b6bf0b8-d900-4308-94c5-40a4ca6e0322) |
| 2 | pass with mocks | 92 | 1 | 1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/40cb582f-1fdc-4b32-8bd7-4a0fcfcf7b7c) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
