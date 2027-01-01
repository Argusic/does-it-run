# Commander

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Keeper-Security/Commander, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/commander

## Pinned environment

- Project commit: `faef1b3c9771619e6ed0e7558fc5d98679c95a7c`
- Test commit: `faef1b3c9771619e6ed0e7558fc5d98679c95a7c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 3.7 to 6.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 3.5 | 3.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/6bcf15f7-edc4-43df-a508-5162b310297f) |
| 2 | pass with mocks | 92 | 3 | 6.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/c17ff7e6-eb47-415c-8505-b6a0a1da63ef) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
