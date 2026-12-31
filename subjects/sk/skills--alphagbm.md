# skills

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/AlphaGBM/skills, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/run/d04eb4bb-b8ee-4469-9583-4af239792d2c

## Pinned environment

- Project commit: `a25c7851213d0d6a29422409fb1118f49c9f90af`
- Test commit: `a25c7851213d0d6a29422409fb1118f49c9f90af`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 3; wall time 2.8 to 6.8 minutes
- Methodology: version 1.9, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 2 | 6.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/d04eb4bb-b8ee-4469-9583-4af239792d2c) |
| 2 | pass with mocks | 92 | 1.5 | 3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/8b49c65e-874f-4530-a165-a09cd918df03) |
| 3 | pass with mocks | 92 | 1 | 2.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/91f5e378-978c-4664-95a7-fea6c33c10b3) |

## What was observed on a clean machine

Attempt 3:

- 2 min: `npx skills add . --list requires Node.js >= 22.20.0 (have 18.19.1); the skills installer cannot run in this container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
