# The-Rustceeans/WinRust

**Verdict: could not verify.** Argusic Score 43.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/The-Rustceeans/WinRust, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/the-rustceeans-winrust

## Pinned environment

- Project commit: `88d9b729f503d11dace4fd57742e48f28c778efd`
- Test commit: `88d9b729f503d11dace4fd57742e48f28c778efd`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 3; wall time 8.3 to 22.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 50 | 8 | 8.8 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/82baf089-9125-4e0d-9627-f6034cf8a175) |
| 2 | fail | 50 | 147 | 22.9 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/3cfc792d-3fdb-4770-9a31-099bb0efa17a) |
| 3 | fail | 30 | 7 | 8.3 | 4 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/c85885e7-ea84-4c41-9253-3cbf2d986bf9) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `No Rust toolchain installed in container`
- 2 min: `build.rs called embed_resource::compile().manifest_required().unwrap() which panics on Linux (no llvm-rc/windres)`
- 1 min: `Cross-compilation needs linker for Windows COFF target`
- 1 min: `payload/ directory required by build.rs was missing`
- 3 min: `Workspace tests ([[test]] targets) and crate tests cannot run on Linux because they link the Windows-only library`
- `Linking Windows binaries fails on Linux: lld-link cannot find kernel32.lib, ntdll.lib, etc. (Windows SDK import libraries not available)`

Attempt 2:

- 5 min: `Windows-native project requires cross-compilation from Linux. No Rust toolchain or Windows SDK available.`
- 8 min: `Missing libgcc_eh and libgcc symbols for Windows GNU target , Rust std references _Unwind_* and personality symbols.`
- 1 min: `windows-sys build script requires dlltool with target prefix (x86_64-w64-mingw32-dlltool), not in PATH.`
- 1 min: `build.rs requires payload/ directory with all listed exes to embed them; directory did not exist.`
- 5 min: `plugins/rust-settings, plugins/topbar, plugins/wintools use MSVC-specific /DELAYLOAD: flags and delayimp.lib, which clang/lld on the GNU target rejects.`
- `No Wine installed on the container , cannot run the cross-compiled Windows PE executables to actually execute tests.`

Attempt 3:

- `MSVC-specific /DELAYLOAD and delayimp.lib linker flags in plugins/topbar/build.rs, plugins/wintools/build.rs, plugins/rust-settings/build.rs prevent cross-compilation with mingw`
- `No Wine available to run compiled Windows PE executables on Linux`
- `Project uses Windows-only APIs (Win32, Registry, services, MFT) that cannot function on Linux`
- `Cargo config had +crt-static which conflicts with mingw CRT on -windows-gnu target`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
