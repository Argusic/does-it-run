# workbuddy2api-panel

**Verdict: runs.** Argusic Score 94.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/linguo2625469/workbuddy2api-panel, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/workbuddy2api-panel

## Pinned environment

- Project commit: `1e23c2b27becc43bb74dfc2101a5fbf9867d6963`
- Test commit: `1e23c2b27becc43bb74dfc2101a5fbf9867d6963`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 2.8 to 27.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 26 | 27.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/3727641b-48d7-45c1-a69b-78cd22c062b8) |
| 2 | pass with mocks | 92 | 13 | 2.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/5050070b-edc1-4bf6-876c-48d92db47cb6) |
| 3 | pass | 100 | 3 | 2.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/0bf51c2f-7fb1-4c1e-b736-cf34f74033cf) |

## What was observed on a clean machine

Attempt 1:

- 20 min: `V compiler does not support .go extension (golang backend removed)`
- 5 min: `Real CodeBuddy OAuth credentials required for upstream API calls`

Attempt 2:

- 2 min: `Go 1.22.5 not found in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
