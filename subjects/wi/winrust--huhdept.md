# WinRust

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/HuhDept/WinRust, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/run/3ced49dd-04dd-4e11-bc29-02808d9476fb

## Pinned environment

- Project commit: `604bca77bfb2d3aa5e768f2f70cdf9d692dee5cf`
- Test commit: `604bca77bfb2d3aa5e768f2f70cdf9d692dee5cf`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 17 to 42.2 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | 23 | 23.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/3ced49dd-04dd-4e11-bc29-02808d9476fb) |
| 2 | pass | 100 | 48 | 42.2 | 7 | 7 | standard | not yet reviewed | [run](https://argusic.com/run/c15651af-7f6b-441d-b55d-794aaac11c57) |
| 3 | pass | 100 | 27 | 17 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/3625a1e8-11ed-4d82-8b7d-c78847e6866e) |

## What was observed on a clean machine

Attempt 1:

- 23 min: `The project requires Windows x64 with MSVC toolchain but runs on Linux (Ubuntu 24.04). The build.rs uses embed-resource (Windows .rc compiler), and the code depends on windows/windows-sys crates (29 compilation errors from std::os::windows`
- 5 min: `The workspace .cargo/config.toml sets rustflags = ['-C', 'target-feature=+crt-static'] which breaks proc-macro compilation (curve25519-dalek-derive) on Linux.`
- 1 min: `payload/ directory is missing (build.rs requires payload/*.exe to embed).`

Attempt 2:

- 1 min: `No Rust toolchain in container`
- 1 min: `Only Linux target installed, project targets Windows`
- 4 min: `No MinGW cross-linker for Windows PE on Linux`
- 2 min: `DELAYLOAD MSVC flags broke MinGW ld.bfd in wintools and rust-settings`
- 3 min: `Empty payload/ directory: build.rs asserts bundled exes`
- 3 min: `Windows PE test binaries can't run on Linux`
- `21 tests failed under Wine (various Windows APIs not implemented)`

Attempt 3:

- 5 min: `wintools/build.rs and rust-settings/build.rs had unconditional /DELAYLOAD linker flags (MSVC-only) which fail with the MinGW/GNU linker. The topbar/build.rs already had the proper cfg guard; wintools and rust-settings were missing it.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
