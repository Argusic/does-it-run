# jkanban

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/riktar/jkanban, licensed Apache-2.0, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/jkanban

## Pinned environment

- Project commit: `c8879d3dd44044b3070d3889cf6cc34e42bf6ce6`
- Test commit: `c8879d3dd44044b3070d3889cf6cc34e42bf6ce6`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 0.8 to 1.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.3 | 1.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/9ee531d7-1c40-46ff-92b8-a25957fc4a1c) |
| 2 | pass with mocks | 92 | 0.12 | 0.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/2e36a8de-bf95-4804-b30b-33e415e5f420) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
