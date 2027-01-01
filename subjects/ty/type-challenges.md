# type-challenges

**Verdict: runs.** Argusic Score 83.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/type-challenges/type-challenges, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/type-challenges

## Pinned environment

- Project commit: `91220864b0cbb84106c3b97e8d116316db2856e7`
- Test commit: `91220864b0cbb84106c3b97e8d116316db2856e7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 2.3 to 13.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 5.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/5c450baa-6505-4a8a-bad6-3ca495edd080) |
| 2 | pass | 100 | 1.1 | 13.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/07e6e1a6-e640-429d-9996-ce961c21b509) |
| 3 | fail | 50 | 0.7 | 2.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/ff521630-0f76-418e-a9de-ff68f54f60a2) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `pnpm 8.12.1 not found in PATH`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
