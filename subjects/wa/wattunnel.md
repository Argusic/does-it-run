# WatTunnel

**Verdict: runs.** Argusic Score 90 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/JohnWatsoon/WatTunnel, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/wattunnel

## Pinned environment

- Project commit: `1fc31f8d53cddf5f204b7f84e3294fa47c3c94b4`
- Test commit: `1fc31f8d53cddf5f204b7f84e3294fa47c3c94b4`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 24.4 to 39.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1 | 39.1 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/20484655-3dc0-4679-8da5-e167f5b76999) |
| 2 | pass | 80 | 0.5 | 24.4 | 1 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/624c014e-64d0-4238-a896-e729a06d3c4a) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Go 1.26+ not found in container (required by go.mod)`
- `unzip not found (build.sh uses it for Satoshi font fetch)`
- `TestKillInteractiveP99, TestKillBulkThroughput, TestKillBurstCap (coded_test.go) timeout under 5-min package limit`

Attempt 2:

- 40 min: `wat package tests hang when more than ~10 bond/long-running tests execute concurrently , TestBondMixedReliableAndDatagram and others fail with timeout due to test harness conflicts`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
