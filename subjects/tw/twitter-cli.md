# twitter-cli

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/jackwener/twitter-cli, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/twitter-cli

## Pinned environment

- Project commit: `9ad16cdf0a49d1fd41792dd0306611044a3570f8`
- Test commit: `9ad16cdf0a49d1fd41792dd0306611044a3570f8`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 3; wall time 1.2 to 2.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.5 | 1.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/b826354c-89ca-461b-b8aa-265c5eaa6756) |
| 2 | pass with mocks | 92 | 1.5 | 2.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/25309dfb-5cd2-49e6-a74f-d61364cbe78e) |
| 3 | pass with mocks | 92 | 2.5 | 1.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/4a079def-272f-4d69-aa7d-2a07df0802b1) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `PEP 668 externally-managed environment blocked system pip install`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
