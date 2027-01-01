# SkillOpt

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/microsoft/SkillOpt, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/skillopt

## Pinned environment

- Project commit: `79124b37e9a6371e13b753f8bcd7adb1e493ade1`
- Test commit: `79124b37e9a6371e13b753f8bcd7adb1e493ade1`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 1.6 to 12.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 1.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/fecc128e-8f9e-4fb6-98c1-5903e3177e97) |
| 2 | pass with mocks | 92 | 12 | 12.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/d57be847-c561-4ad5-9c07-14aabecaea01) |
| 3 | pass | 100 | 0.5 | 7.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/5755f586-5d78-4ba2-b9c4-bc93b51869a9) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
