# iFixAi

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ifixai-ai/iFixAi, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/ifixai

## Pinned environment

- Project commit: `a97869975ff7d3c65558060fbb926efe6c0da452`
- Test commit: `a97869975ff7d3c65558060fbb926efe6c0da452`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 2.7 to 2.9 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2.5 | 2.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/3eb61ce7-8ea4-4b47-8346-b7880ad6b00b) |
| 2 | pass with mocks | 92 | 1.5 | 2.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/65741ebc-15d7-4cad-b0bc-e0c5a7594dc2) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
