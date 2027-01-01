# satoriDB

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/nubskr/satoriDB, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/satoridb

## Pinned environment

- Project commit: `860205d4b1957a975a645c8fd66983eef30a6a17`
- Test commit: `860205d4b1957a975a645c8fd66983eef30a6a17`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 2; wall time 30.5 to 41.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 41.4 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/f46f0fed-e310-4308-9d9d-396673bc7aea) |
| 2 | fail | 20 | n/a | 30.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/feb9374a-ff63-48fb-aab4-6ba09c87ea78) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `No Rust toolchain in container`
- 3 min: `clang-sys crate build failure: could not find libclang.so`
- `librocksdb-sys linker failure: libclang.so.20.1 not found at runtime`
- 2 min: `Tests hang on SatoriDb::builder() because Placement::Fixed pins to CPU 0-3 but container CPUs are [12,95,108,191]`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
