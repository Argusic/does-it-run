# ketch

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/1broseidon/ketch, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/ketch

## Pinned environment

- Project commit: `af4448b3156112b6adaeccbfb2c5b4efe293005b`
- Test commit: `af4448b3156112b6adaeccbfb2c5b4efe293005b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2 to 2.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/60559c52-5304-4710-badd-019070e5d727) |
| 2 | pass | 100 | 5 | 2.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/adf30018-6e92-4e57-a7bc-90a1e68049f6) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `Go not installed in container`

Attempt 2:

- 3 min: `Go 1.25.7 not pre-installed in container (no root, no apt)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
