# moli

**Verdict: runs.** Argusic Score 46.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/lexmount/moli, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/moli

## Pinned environment

- Project commit: `faa73d360ed5d2f5ddbf4bf24aebd69803a6a01d`
- Test commit: `faa73d360ed5d2f5ddbf4bf24aebd69803a6a01d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 36.5 to 58.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 58.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/31119ef7-d534-472a-90c3-910080cbaa34) |
| 2 | fail | 20 | n/a | 43.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/01da48b3-7ca9-463a-b68a-34b9330743ed) |
| 3 | pass | 100 | 14 | 36.5 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/fe73ea2e-5be4-4328-8e7c-1dcc69324fc1) |

## What was observed on a clean machine

Attempt 3:

- 1 min: `No Rust toolchain in container (cargo/rustc not found)`
- 3 min: `aws-lc-sys build failed: bindgen could not find libclang`
- 2 min: `aws-lc-sys bindgen failed: stddef.h not found`
- 5 min: `yeslogic-fontconfig-sys build failed: fontconfig.pc not found`
- 4 min: `rustc compiling moli-renderer-v8 killed by cgroup OOM under parallel Cargo build`
- 3 min: `Final link failed with undefined PNG/BZ2 symbols from static freetype archive`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
