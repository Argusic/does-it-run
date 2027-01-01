# Velt

**Verdict: could not verify.** Argusic Score 35 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/XingLingQAQ/Velt, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/velt

## Pinned environment

- Project commit: `d2a920721cfe2a0f05982b386fc45d416352347c`
- Test commit: `d2a920721cfe2a0f05982b386fc45d416352347c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 2; wall time 10.9 to 21.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 50 | 40 | 21.9 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/fc1e95ef-fe96-47f6-90ba-42f52ebeedb7) |
| 2 | fail | 20 | 5 | 10.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/c85d1be7-c710-4e6a-88c1-657975de3501) |

## What was observed on a clean machine

Attempt 1:

- 15 min: `Ubuntu libwine package extracted without root is missing builtin zlib1.dll and some Win32 DLLs needed by the cross-compiled test executables`
- 5 min: `velt-setup and velt-app build scripts unconditionally call rc.exe and link Windows cabinet.dll, failing on Linux hosts`
- 5 min: `LLVM MinGW linker needs -lgcc_eh and -lgcc which don't exist in the toolchain`
- `Wine 9.0 lacks SystemTimeToTzSpecificLocalTimeEx (kernel32) causing velt-core history tests to abort`
- `Wine 9.0 lacks propsys.dll.VariantToPropVariant causing velt-ui accessibility tests to abort`

Attempt 2:

- 60 min: `Linking Windows PE executables requires Windows SDK import libraries (kernel32.lib, ntdll.lib, etc.) which are not available on Linux. cargo check succeeds for all 6 workspace crates and their test code when cross-compiling with x86_64-pc-w`
- 5 min: `velt-setup build script fails on Linux: it uses #[link(name = "cabinet")] to call Windows Cabinet compression APIs (CreateCompressor, Compress, CloseCompressor) from a host-compiled build script. No libcabinet-dev is available.`
- 10 min: `Tests cannot run: all 6593 lines of test code use Windows-specific APIs (std::os::windows, Win32 syscalls, COM). Tests require a Windows kernel and cannot execute on Linux.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
