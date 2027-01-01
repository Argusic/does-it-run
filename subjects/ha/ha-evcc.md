# ha-evcc

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/marq24/ha-evcc, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/ha-evcc

## Pinned environment

- Project commit: `d5b68cac2d8b013e43bfacebb9a7a89e1f648dfc`
- Test commit: `d5b68cac2d8b013e43bfacebb9a7a89e1f648dfc`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 5 to 6.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 10 | 6.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/758fe311-e400-4199-bb25-486fb71d546e) |
| 2 | pass with mocks | 92 | 2 | 5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/5da496e5-4a39-4662-890f-6d355ffa2248) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
