# coreutils

**Verdict: runs.** Argusic Score 94.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/microsoft/coreutils, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/run/4efbff6a-8a1a-4942-9f27-dfbde5e786e4

## Pinned environment

- Project commit: `09f098d288f08a8071acf6dce9671a63ffb2e575`
- Test commit: `09f098d288f08a8071acf6dce9671a63ffb2e575`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 9.2 to 27.4 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 15 | 27.4 | 10 | 10 | standard | not yet reviewed | [run](https://argusic.com/run/4efbff6a-8a1a-4942-9f27-dfbde5e786e4) |
| 2 | pass with mocks | 92 | 8 | 9.2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/3c3e0d84-a688-4f3a-971b-b2d02b1a4576) |
| 3 | pass | 100 | 11 | 11.6 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/dd5c7f31-edf7-4f55-ad38-914dcb9b7181) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `No Rust toolchain installed`
- 0.5 min: `Git submodules not initialized`
- 2 min: `ntsort/sort.c requires windows.h (Windows-only native sort)`
- 1 min: `winresource requires Windows SDK for manifest compilation`
- 2 min: `ntfind crate uses windows_sys for DOS-style find command`
- 3 min: `main.rs unconditionally used windows_sys types (Console, TerminateProcess, etc.)`
- 1 min: `manager.rs is Windows-only (registry, pipes, shell integration)`
- 1 min: `stat.rs missing metadata_get_time import on Linux (was only imported on Windows)`
- 1 min: `stat.rs used entries::gid2grp/uid2usr without importing uucore::entries`
- 1 min: `binary_path/name functions from upstream coreutils crate not available`

Attempt 2:

- 8 min: `Cross-compilation to Windows targets (x86_64-pc-windows-msvc, x86_64-pc-windows-gnu) failed: missing MSVC compiler toolchain and mingw-w64 cross-compiler. No root access to install system packages.`
- 2 min: `uu_stat crate had compile errors on Linux: metadata_get_time was imported from uucore::nt (Windows-only) instead of uucore::fsext, and entries module was not imported on unix.`

Attempt 3:

- 2 min: `Build failed: deps/ntsort/sort.c requires windows.h (Windows-only C code)`
- 1 min: `Build failed: winresource crate requires Windows SDK for manifest embedding`
- 3 min: `Build failed: windows-sys imports in main.rs/nthelpers.rs/manager.rs unavailable on Linux`
- 2 min: `Build failed: uu_stat and uu_uptime have Windows-specific code (metadata_get_time, entries module)`
- 1 min: `Build failed: manager.rs on Linux returned UResult<()> but utility map expected i32 fn pointer`
- 1 min: `Build failed: unstable str_as_str in build.rs with 2024 edition`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
