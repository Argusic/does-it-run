# linkit

**Verdict: runs.** Argusic Score 50 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/blue-idea/linkit, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/linkit

## Pinned environment

- Project commit: `9edfebb69078c154a1306867eb0d52223e12f1ac`
- Test commit: `9edfebb69078c154a1306867eb0d52223e12f1ac`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 1.3 to 2.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 2.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/67f80360-f1ca-4e4c-9533-280329822357) |
| 2 | fail | 0 | 5 | 1.3 | 3 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/519ecadd-4810-46db-80c8-e53b8d16737f) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Test file used import.meta.dirname which is Node 21+ only; container has Node v18`

Attempt 2:

- 1 min: `No Go compiler available (go not installed)`
- 2 min: `check-identity/main.go depends on unreachable internal packages (github.com/blue-idea/collection/config, internal/settingsstore) not in this repo`
- 1 min: `The application source code is not published in this repository per the README , this is only the infrastructure/docs/screenshots/homebrew-tap repo`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
