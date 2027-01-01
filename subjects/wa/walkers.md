# walkers

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/podusowski/walkers, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/walkers

## Pinned environment

- Project commit: `ff299708f1d7217638bc02c72ea75f01658c2d86`
- Test commit: `ff299708f1d7217638bc02c72ea75f01658c2d86`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 5.8 to 25.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 10 | 25.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/02ba5e03-9bc8-40ad-b5a1-36eb419ec614) |
| 2 | pass with mocks | 92 | 2.5 | 5.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/46dad232-6116-4f23-a6ba-7c5a3df30132) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
