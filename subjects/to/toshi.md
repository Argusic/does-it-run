# Toshi

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/toshi-search/Toshi, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/toshi

## Pinned environment

- Project commit: `a13a51820bdb025b1c0556a4e49be2e5b97fbeca`
- Test commit: `a13a51820bdb025b1c0556a4e49be2e5b97fbeca`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 7.2 to 10.7 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 4 | 7.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/c05cdd3b-a5c9-4a1d-b7b6-def07481efb2) |
| 2 | pass | 100 | 7 | 10.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/4f475a1d-913c-4fc6-8942-37b444094e84) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `Rust toolchain not found`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
