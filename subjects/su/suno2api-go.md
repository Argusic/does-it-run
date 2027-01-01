# suno2api-go

**Verdict: runs.** Argusic Score 90 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/flymuxdotdev/suno2api-go, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/suno2api-go

## Pinned environment

- Project commit: `991f0a2308868af431ffd1b76fefe9816cd1e919`
- Test commit: `991f0a2308868af431ffd1b76fefe9816cd1e919`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 2; wall time 5.1 to 17 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 80 | 5.8 | 5.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/63250bf0-e1a0-491e-bad7-e7615aeee824) |
| 2 | pass | 100 | 17 | 17 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/ef1afce3-70aa-48cd-990a-7b5447d7c5d3) |

## What was observed on a clean machine

Attempt 2:

- 3 min: `Required Docker, Go 1.26+, Node 26+ and pnpm 12 were absent; the system had Node 18 and no Go or Docker.`
- 2 min: `The extracted PostgreSQL and Redis binaries initially failed due to missing libpq.so.5, liblzf.so.1 and libjemalloc.so.2.`
- 1 min: `pnpm test:browser:install ran Playwright with --with-deps and blocked on a sudo password.`
- 4 min: `The Playwright Chromium download stalled at about 18 MiB.`
- 2 min: `The first pnpm test run failed before executing tests because chromium_headless_shell-1217 was missing.`
- 1 min: `The MinIO server download URL returned HTTP 410.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
