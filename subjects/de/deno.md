# deno

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/denoland/deno, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/deno

## Pinned environment

- Project commit: `c47fc1c0d453d6b077002749dcbf7e1d988b6139`
- Test commit: `c47fc1c0d453d6b077002749dcbf7e1d988b6139`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 55.5 to 55.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 23 | 55.5 | 5 | 5 | standard | reviewed on 2027-01-01 | [run](https://argusic.com/run/8b9c1dc3-f435-405c-a4db-74765fb61c65) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `No Rust toolchain installed`
- 2 min: `libclang not found (bindgen/libsqlite3-sys build failed)`
- 1 min: `stdarg.h not found by clang/bindgen`
- 14 min: `Disk full (41G build artifacts)`
- 2 min: `Test server failed on IPv6 bind (IPv6 disabled in container)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
