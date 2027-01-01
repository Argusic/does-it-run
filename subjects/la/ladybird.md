# ladybird

**Verdict: runs.** Argusic Score 42.8 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/LadybirdBrowser/ladybird, licensed BSD-2-Clause, written in Rust.

Evidence and recordings: https://argusic.com/subject/ladybird

## Pinned environment

- Project commit: `a71cffae5ad9d29729bb3364a49a637895286e1f`
- Test commit: `a71cffae5ad9d29729bb3364a49a637895286e1f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 7.8 to 64.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 93.33 | 6 | 7.8 | 3 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/fe13f4ce-4baa-40d3-b6cd-d784bc110364) |
| 2 | fail | 20 | 0 | 64.1 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/ab7ffc2a-46df-40c6-8d2b-a25ffcf1c340) |
| 3 | fail | 15 | 22 | 23.7 | 8 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/9d9dd7b7-3f63-40a2-beb1-f9149143f77a) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Rust toolchain not installed`
- `Python meta tests required LADYBIRD_SOURCE_DIR env var`
- 2 min: `Full C++/CMake build requires CMake 3.30+, Qt 6.10+, libedit, ninja, and other dependencies not available without root`

Attempt 2:

- 45 min: `vcpkg C++ dependencies failed to build (libunistring autoreconf, gperf, libmount, sdl3) due to missing autotools toolchain integration in container environment`
- `System Qt6 (6.4.2) too old; project requires >=6.10`
- `C++ build requires SDL3 which is unavailable as system package and vcpkg build failed`

Attempt 3:

- 6 min: `cmake 3.28.3 too old (need 3.30+)`
- `ninja not installed`
- 10 min: `Rust toolchain missing`
- 14 min: `No C++23 compiler (gcc 13)`
- 1 min: `zip and unzip not installed`
- 1 min: `libedit-dev not installed`
- `vcpkg dependency build requires many hours (skia, icu, ffmpeg, openssl, etc.) and system is resource-constrained (4 cores, 756MB RAM, no swap)`
- `Missing system packages: nasm, Qt 6.10+ dev headers, libdrm-dev, libgl1-mesa-dev, libpulse-dev, glslang-tools, libncurses-dev, fonts-liberation2 (cannot install without root)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
