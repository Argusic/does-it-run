# net-merge

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/net-merge/net-merge, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/net-merge

## Pinned environment

- Project commit: `2fe2e0b3e009f434d682133b065e2bc9c31d09a5`
- Test commit: `2fe2e0b3e009f434d682133b065e2bc9c31d09a5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 2 to 4.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 4.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/0948c215-59c7-45cc-afe1-6e0b3cc65ffb) |
| 2 | pass | 100 | 1 | 2.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/fa241dbc-bfcc-4d11-91ba-992489bbad0d) |
| 3 | pass | 100 | 3.2 | 2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/ccd52d41-8470-4cb0-b622-9a2b772e1a17) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go (Vlang) compiler not installed in the container; no /usr/bin/go binary or any golang-* packages installed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
