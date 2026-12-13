# examples

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/chromedp/examples, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/run/8abd75fe-024c-4a3d-8ebe-8cd07b2793b5

## Pinned environment

- Project commit: `d25ef08a50326a3f6de61f157e3abee69c898d03`
- Test commit: `d25ef08a50326a3f6de61f157e3abee69c898d03`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 6.1 to 9.5 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 6 | 6.1 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/8abd75fe-024c-4a3d-8ebe-8cd07b2793b5) |
| 2 | pass | 100 | 9 | 9.5 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/5e5c2301-666d-4a51-9391-ad96dd48d3a0) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go 1.27 not installed in container`
- 3 min: `Chrome not installed in container`
- 1 min: `Chrome sandbox fails for non-root user (uid 1001)`

Attempt 2:

- 2 min: `Go 1.27 not installed`
- 5 min: `No Chrome/Chromium browser found`
- 2 min: `Chrome fails with 'No usable sandbox!' due to unprivileged user namespace restrictions`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
