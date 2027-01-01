# toapi

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/elliotgao2/toapi, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/toapi

## Pinned environment

- Project commit: `fae6ec5f4f6ffcbf341a91819107546e05056ddf`
- Test commit: `fae6ec5f4f6ffcbf341a91819107546e05056ddf`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 0.9 to 2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.25 | 2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/b71ce919-6422-4e34-a92c-ac3eda731967) |
| 2 | pass | 100 | 2 | 1.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/afd79797-2baa-4e83-b4a2-5428469f6786) |
| 3 | pass with mocks | 92 | 0.1 | 0.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/33b60c16-36f3-4da9-b2dd-c50e060d4b81) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
