# install-nothing

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/buyukakyuz/install-nothing, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/install-nothing

## Pinned environment

- Project commit: `e2d1224c4cf70a35736d9a3f1a60cb2e7661f372`
- Test commit: `e2d1224c4cf70a35736d9a3f1a60cb2e7661f372`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 2; wall time 0.3 to 5.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.7 | 5.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/68b3e5f6-6a99-44b2-b251-2a7960b8600c) |
| 2 | fail | 20 | n/a | 0.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/47557d80-874b-41e7-9b65-98d3dd81014f) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
