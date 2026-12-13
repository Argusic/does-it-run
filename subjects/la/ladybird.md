# ladybird

**Verdict: runs.** Argusic Score 56.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/LadybirdBrowser/ladybird, licensed BSD-2-Clause, written in Rust.

Evidence and recordings: https://argusic.com/subject/ladybird

## Pinned environment

- Project commit: `a71cffae5ad9d29729bb3364a49a637895286e1f`
- Test commit: `a71cffae5ad9d29729bb3364a49a637895286e1f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 7.8 to 64.1 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 93.33 | 6 | 7.8 | 3 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/fe13f4ce-4baa-40d3-b6cd-d784bc110364) |
| 2 | fail | 20 | 0 | 64.1 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/ab7ffc2a-46df-40c6-8d2b-a25ffcf1c340) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Rust toolchain not installed`
- `Python meta tests required LADYBIRD_SOURCE_DIR env var`
- 2 min: `Full C++/CMake build requires CMake 3.30+, Qt 6.10+, libedit, ninja, and other dependencies not available without root`

Attempt 2:

- 45 min: `vcpkg C++ dependencies failed to build (libunistring autoreconf, gperf, libmount, sdl3) due to missing autotools toolchain integration in container environment`
- `System Qt6 (6.4.2) too old; project requires >=6.10`
- `C++ build requires SDL3 which is unavailable as system package and vcpkg build failed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
