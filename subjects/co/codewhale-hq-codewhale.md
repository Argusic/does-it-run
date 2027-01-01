# codewhale-hq/Codewhale

**Verdict: runs.** Argusic Score 46.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/codewhale-hq/Codewhale, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/codewhale-hq-codewhale

## Pinned environment

- Project commit: `b131357276568aa969d573129efa0d77c09f68cd`
- Test commit: `b131357276568aa969d573129efa0d77c09f68cd`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 18.5 to 59.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 35.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/162dfe11-1013-492a-b41f-fe7e1c8ea0eb) |
| 2 | fail | 20 | n/a | 18.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f9edc5e7-eff5-4f07-83b6-98c7d83c32de) |
| 3 | pass | 100 | 18 | 59.2 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/59c68f33-79d7-4296-8de7-c755301c8877) |

## What was observed on a clean machine

Attempt 3:

- 2 min: `Rust toolchain not installed`
- 3 min: `libdbus-1-dev headers not found (system package not installable without root)`
- 10 min: `Release build and TUI test compilation OOM-killed (SIGKILL)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
