# lnx

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/lnx-search/lnx, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/lnx

## Pinned environment

- Project commit: `885e6727196aa1dda9bb88fedcb45d14a9284770`
- Test commit: `885e6727196aa1dda9bb88fedcb45d14a9284770`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 1.4 to 22.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 7.5 | 22.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/1b5f7788-2f18-401b-98ae-df14098c83c1) |
| 2 | pass | 100 | 1 | 1.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/b7464da4-a9f6-423a-b332-b2c416f4c41a) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `No Rust toolchain installed in the container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
