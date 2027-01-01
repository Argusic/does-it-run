# ru-marketplace-mcp

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Vladimir-Human/ru-marketplace-mcp, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/ru-marketplace-mcp

## Pinned environment

- Project commit: `8d233fb5393d06c8124e9b51d15cd0390df8d5dd`
- Test commit: `8d233fb5393d06c8124e9b51d15cd0390df8d5dd`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 9.5 to 15.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.1 | 9.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/84e35bd7-62d3-487d-b4ec-536ed1d32c29) |
| 2 | pass with mocks | 92 | 5.2 | 15.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/86f34451-2c66-4dd7-a054-2838bcd0268e) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
