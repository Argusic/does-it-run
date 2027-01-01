# ha-wyzeapi

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/SecKatie/ha-wyzeapi, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/ha-wyzeapi

## Pinned environment

- Project commit: `2c0a74b9035a7de6be499202d0eeb5600b7ef72a`
- Test commit: `2c0a74b9035a7de6be499202d0eeb5600b7ef72a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 1.7 to 2.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 6 | 2.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/6e6b0858-d37b-4d81-bdc1-2a6749aa1c00) |
| 2 | pass with mocks | 92 | 0.3 | 1.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/22f0b3b9-572f-4805-969d-021b7bc44a91) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
