# awesome-claude-code-toolkit

**Verdict: runs with mocks.** Argusic Score 76 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/rohitg00/awesome-claude-code-toolkit, licensed Apache-2.0, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/awesome-claude-code-toolkit

## Pinned environment

- Project commit: `af901c551be664b5feb072a63600c9cb87c06ac1`
- Test commit: `af901c551be664b5feb072a63600c9cb87c06ac1`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 2; wall time 0.9 to 1.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 2 | 0.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f742d665-ca08-4a34-adc7-4091f446efb7) |
| 2 | fail | 60 | 1.1 | 1.3 | 1 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/d183f7ef-ac79-40a9-a1c6-351f6838e842) |

## What was observed on a clean machine

Attempt 2:

- `None encountered`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
