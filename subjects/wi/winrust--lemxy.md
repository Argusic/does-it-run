# WinRust

**Verdict: runs.** Argusic Score 80.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Lemxy/WinRust, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/run/ca1f8a58-645b-4346-9e59-3bb4c34a77e2

## Pinned environment

- Project commit: `92bdf064a72f9332487d6403fb8e2da7196d98f9`
- Test commit: `92bdf064a72f9332487d6403fb8e2da7196d98f9`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run, run with mocked services
- Valid runs: 3; wall time 9.4 to 39.3 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 50 | 12 | 12.7 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/ca1f8a58-645b-4346-9e59-3bb4c34a77e2) |
| 2 | pass | 100 | 36 | 39.3 | 9 | 9 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/43670431-48d2-48e8-8ed2-89ea879793f7) |
| 3 | pass with mocks | 92 | 25 | 9.4 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/3e422340-e828-4c48-9771-dd73d6197d0e) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `No Rust compiler installed in container`
- 3 min: `curve25519-dalek-derive proc-macro fails with +crt-static on Linux host target`
- 2 min: `embed_resource::compile build step needs llvm-rc (Windows resource compiler) not available on Linux`
- 1 min: `payload/ directory missing plugin exes that build.rs embeds`
- `Windows SDK import libraries (kernel32.lib, ntdll.lib, etc.) not available on Linux; cannot link Windows binaries`
- `ring crate (dependency of chrome-rs) needs MSVC lib.exe for assembly code generation`

Attempt 2:

- 5 min: `Linux host build failed because .cargo/config.toml applied MSVC crt-static flags to Linux proc-macro crates.`
- 9 min: `Windows GNU builds of topbar and rust-settings failed on MSVC-only /DELAYLOAD and delayimp.lib linker flags.`
- 1 min: `Host-target cargo test failed with E0433/E0599 because Windows-only Command APIs are unavailable on Linux.`
- 2 min: `Test runner initially failed: cargo was off PATH, wine/dlltool/windres were not found, and sh rejected PIPESTATUS.`
- 3 min: `winrust-common svc::tests::reads_live_services failed: got None, expected Some("auto").`
- 3 min: `rtaskmgr-win32: 38 passed, 5 failed, then Wine aborted on unimplemented dxgi.dll.D3DKMTQueryAdapterInfo.`
- 3 min: `rust-explorer: 47 passed, 2 failed, 4 ignored; Wine exposed no expected desktop fixtures and had no PowerShell.`
- 3 min: `topbar: 59 passed, 1 failed on layout_short_uses_rop_for_romanian_programmers, then Wine aborted on unimplemented propsys.dll.VariantToInt32.`
- 1 min: `Cleanup pkill -f wiztree.exe matched and terminated its own shell with exit 143.`

Attempt 3:

- 5 min: `embed-resource build-dependency requires windres (mingw-w64) which is not available on Linux`
- 3 min: `cargo .cargo/config.toml used 'crt-static' rustflag globally, which breaks proc-macro compilation on the Linux host`
- 5 min: `Windows target linking requires dlltool (windows-gnu) or Windows SDK import libs (windows-msvc), neither available on Linux`
- 1 min: `payload/ directory with embedded exe stubs was missing for build.rs`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
