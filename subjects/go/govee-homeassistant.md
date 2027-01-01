# govee-homeassistant

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/lasswellt/govee-homeassistant, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/govee-homeassistant

## Pinned environment

- Project commit: `1bc6e2faf31da8b8fc8edb40083ee9e881a82919`
- Test commit: `1bc6e2faf31da8b8fc8edb40083ee9e881a82919`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 6.3 to 6.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 3 | 6.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f3d2c6ec-5f5e-44eb-aedc-459b8e035fd2) |
| 2 | pass | 100 | 5 | 6.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/29f1e980-6b60-49d3-bd09-e1c2ace2c2a4) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
