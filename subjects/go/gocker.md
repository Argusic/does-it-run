# gocker

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/boracomet/gocker, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/gocker

## Pinned environment

- Project commit: `278f36070ce657db0e2519c955d2646be7807a76`
- Test commit: `278f36070ce657db0e2519c955d2646be7807a76`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 10.6 to 12.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 12.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/91358f3a-4d69-4114-b28e-58de6387ac36) |
| 2 | pass | 100 | 9 | 10.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/df0dccb6-1cca-42c6-ad26-49e5f275a4c6) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `Go 1.27.5 not installed in container; downloaded from go.dev`
- `internal/update: 4 tests fail because /.dockerenv exists , Guard.possible() returns errContainer, preventing update simulation`

Attempt 2:

- 6 min: `possible() in internal/update/update.go checks for /.dockerenv and returns errContainer in this container environment, breaking 6 update tests`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
