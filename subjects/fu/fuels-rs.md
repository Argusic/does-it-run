# fuels-rs

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/FuelLabs/fuels-rs, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/fuels-rs

## Pinned environment

- Project commit: `770d30adc2dcca1b790e1627c5a9114a62c5c53b`
- Test commit: `770d30adc2dcca1b790e1627c5a9114a62c5c53b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 27.6 to 27.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 18 | 27.6 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/416c6a6b-fca3-45ee-9b9c-aaf62377ab5d) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `fuel-core version mismatch: installed fuel-core 0.48.2 via fuelup but SDK requires 0.49.0, causing --enable-fee-assets flag not found and 14 fee_assets tests failing`
- 3 min: `Cost estimation tests off by 1 (549 vs 550, 8162 vs 8163, 843 vs 844, 6801 vs 6802, 7672 vs 7673) due to gas calculation differences between fuel-core versions`
- `AWS integration tests (2 tests) require Docker to run a KMS testcontainers container; Docker socket not available in this container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
