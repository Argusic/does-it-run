# umya-spreadsheet

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/MathNya/umya-spreadsheet, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/umya-spreadsheet

## Pinned environment

- Project commit: `7dcfb44e685457ae16567fe6331bca830d071599`
- Test commit: `7dcfb44e685457ae16567fe6331bca830d071599`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3.3 to 4.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 3.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/8c2ed06f-9964-4ce7-86ed-1bfddc54be34) |
| 2 | pass | 100 | 0.4 | 4.3 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/5981823b-194f-4246-babe-d118f3cd11a3) |

## What was observed on a clean machine

Attempt 2:

- 0.4 min: `Rust toolchain not installed in container (no rustc, no cargo)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
