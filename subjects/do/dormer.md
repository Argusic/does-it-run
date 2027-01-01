# dormer

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/danielwh2/dormer, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/dormer

## Pinned environment

- Project commit: `cd352b44eadf25c51ba0e998cbca54fc68d754f5`
- Test commit: `cd352b44eadf25c51ba0e998cbca54fc68d754f5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 8.3 to 17.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 8.3 | 3 | 3 | standard | reviewed on 2026-12-27 | [run](https://argusic.com/run/3c5d581c-7c28-4008-8b45-c9f9b89bdfc4) |
| 2 | pass with mocks | 92 | 18 | 17.7 | 7 | 7 | standard | not yet reviewed | [run](https://argusic.com/run/5c9f2aba-8c38-4832-88b3-6d8456b59a5d) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Rust toolchain (rustc/cargo) not installed`
- `Blood build system unavailable on Linux`
- `Objective-C native runtime code requires macOS (AppKit, WebKit, IOSurface, QuartzCore)`

Attempt 2:

- 2 min: `No Rust/Cargo toolchain in container`
- 1 min: `No Blood build system in container`
- 3 min: `No Clang 16+ compiler (Blood prerequisite on Linux)`
- 3 min: `Rust 1.83.0 too old for edition2024 crate feature`
- 1 min: `Rust standard library not installed for target`
- 5 min: `macOS-only ObjC native code (AppKit/WebKit) will not link on Linux`
- 1 min: `libz.so not found by linker`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
