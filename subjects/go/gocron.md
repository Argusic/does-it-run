# gocron

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/flohoss/gocron, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/gocron

## Pinned environment

- Project commit: `70e57b9895b947bc6c52ef6a30c9786820f5d8b5`
- Test commit: `70e57b9895b947bc6c52ef6a30c9786820f5d8b5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 1.9 to 4.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 4.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/166089e1-42fa-4753-ac85-37f2a9524e3f) |
| 2 | pass | 100 | 2 | 1.9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/e8b83903-edb6-40c7-a362-2c4e32974d33) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `Go 1.27.1 not pre-installed in environment, had to download and install manually`
- `Software install only supports Debian (detected Ubuntu) - software list skipped`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
