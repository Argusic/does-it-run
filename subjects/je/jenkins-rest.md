# jenkins-rest

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/cdancy/jenkins-rest, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/jenkins-rest

## Pinned environment

- Project commit: `75206d967913135b5dc2dd89ae183d37d94dcc9d`
- Test commit: `75206d967913135b5dc2dd89ae183d37d94dcc9d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 3.1 to 4.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 4.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/46af80a3-db28-41bd-9a2e-632f73d54715) |
| 2 | pass with mocks | 92 | 3 | 3.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/8f04e546-be4d-4a29-a82b-5154f23d1b2c) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
