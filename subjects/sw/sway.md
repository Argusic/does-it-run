# sway

**Verdict: runs.** Argusic Score 72.2 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/FuelLabs/sway, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/sway

## Pinned environment

- Project commit: `71d88899a38b18e314c1e51ef94d004f7e70589d`
- Test commit: `71d88899a38b18e314c1e51ef94d004f7e70589d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 26.5 to 51.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 26.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/716b6dca-5c7f-411b-bc73-d7d8e273a0b0) |
| 2 | pass | 100 | 10 | 45.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/4db2c50e-4ac7-46b7-b8a0-d0a1f1ab0a02) |
| 3 | pass | 96.67 | 15 | 51.6 | 6 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/6fc86ae6-9c82-4424-be07-cc7c2170cce2) |

## What was observed on a clean machine

Attempt 2:

- 5 min: `mark-flaky-tests v1.0.2 crate has conflicting trait impl for 'IsFailure' on type '!' with rustc 1.100.1 because the never type is now stable and conflicts with 'std::convert::Infallible'`

Attempt 3:

- 2 min: `rustc/cargo/rustup not installed in container`
- 12 min: `cargo test failed to compile dev-dependency mark-flaky-tests 1.0.2 under default stable Rust 1.100.1 (E0119 conflicting IsFailure impls for !)`
- 7 min: `cargo test exhausted the 40G overlay (target reached 36G): 'No space left on device' and linker SIGBUS`
- 6 min: `forc-debug cli_integration::test_cli failed: 'Failed to start fuel-core: No such file or directory'`
- 8 min: `forc-debug cli_integration::test_cli still panicked at cli_integration.rs:36:37 after fuel-core started, timing out waiting for rustyline bracketed-paste escape ESC[?2004h in the rexpect pty`
- 15 min: `sway-lsp --test lib aborted with 'thread has overflowed its stack' under plain debug cargo test (2MB default test-thread stack)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
