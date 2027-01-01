# roommind

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/snazzybean/roommind, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/roommind

## Pinned environment

- Project commit: `92a56a9394b72d7a247d92b8ac588ad270cf7ba8`
- Test commit: `92a56a9394b72d7a247d92b8ac588ad270cf7ba8`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 2.6 to 2.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 1.5 | 2.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/b1232cda-2ca3-4b46-bbe7-e3e52e5a8d19) |
| 2 | pass | 100 | 0.5 | 2.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/2200a48f-a36c-45a5-bad5-c993e964da1b) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
