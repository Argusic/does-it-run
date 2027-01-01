# zrepl

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/zrepl/zrepl, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/zrepl

## Pinned environment

- Project commit: `d916c93cf939711d6632b0c8e812c04ffcaaf5ef`
- Test commit: `d916c93cf939711d6632b0c8e812c04ffcaaf5ef`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4.6 to 9.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 9.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/16ed1f45-6c46-4539-a7fc-30d5ebed3095) |
| 2 | pass | 100 | 6 | 4.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/1fae6239-a3e5-4211-b002-262dae33389e) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `Go compiler (golang) not found in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
