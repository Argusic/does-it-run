# FutureSDR

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/FutureSDR/FutureSDR, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/futuresdr

## Pinned environment

- Project commit: `729f7aeba9fc47a5f5d8a2c88568ef78f6f868a8`
- Test commit: `729f7aeba9fc47a5f5d8a2c88568ef78f6f868a8`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 12.8 to 14.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 35 | 14.8 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/c9a9fa85-4cdd-457e-b906-1a65e6e96f3d) |
| 2 | pass | 100 | 17 | 12.8 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/3d700819-1bcb-4b4b-8c68-f333a6a8bb80) |

## What was observed on a clean machine

Attempt 1:

- 10 min: `Rust toolchain not installed`
- `SoapySDR system library not found (feature soapy)`
- `ALSA system library not found (feature audio)`
- 3 min: `trybuild compile-fail stderr mismatched nightly 1.101.0 compiler output`

Attempt 2:

- 2 min: `SoapySDR system library not found (feature soapy)`
- 1 min: `ALSA system library not found (feature audio)`
- 2 min: `trybuild compile-fail .stderr mismatches from new nightly error messages`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
