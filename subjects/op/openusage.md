# openusage

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/janekbaraniewski/openusage, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/openusage

## Pinned environment

- Project commit: `14b59cbb121d0d762b5d3198f3b03f93e7900b18`
- Test commit: `14b59cbb121d0d762b5d3198f3b03f93e7900b18`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 3.8 to 6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2.5 | 6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/9b50ff36-2ea1-4606-9132-b8da57e70093) |
| 2 | pass with mocks | 92 | 2 | 3.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/6791b743-daaa-46a9-b660-a38f582379d4) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
