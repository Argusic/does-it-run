# umadev

**Verdict: runs with mocks.** Argusic Score 56 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/umacloud/umadev, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/umadev

## Pinned environment

- Project commit: `4fe51fa2cd67afd0a170c548984f285133aeb32d`
- Test commit: `4fe51fa2cd67afd0a170c548984f285133aeb32d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 2; wall time 10.8 to 20.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 2 | 10.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/c863075f-2cf6-442b-82ca-22f29f7412d2) |
| 2 | fail | 20 | n/a | 20.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/77fbf555-face-4ca2-9ba3-7b5a68961633) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
