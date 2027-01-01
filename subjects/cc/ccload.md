# ccLoad

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/caidaoli/ccLoad, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/ccload

## Pinned environment

- Project commit: `cb482969c559b08bc66e35ae26cdbc97ace46b8c`
- Test commit: `cb482969c559b08bc66e35ae26cdbc97ace46b8c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 10.4 to 10.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 10.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/804297bc-d361-411d-b403-a55fa73a5581) |
| 2 | pass | 100 | 7 | 10.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/bb380542-b2a7-4bf4-81c6-7f26a635c95b) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `race test in internal/app timed out (goroutine leak: stats_cache.cleanupWorker not stopping between test cases in channel_management_sub2api_test.go)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
