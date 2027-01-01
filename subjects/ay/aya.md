# aya

**Verdict: runs.** Argusic Score 93.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/aya-rs/aya, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/aya

## Pinned environment

- Project commit: `df926b48e958e96ca7474f09c6db9ec1ed16eb7a`
- Test commit: `df926b48e958e96ca7474f09c6db9ec1ed16eb7a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 6.1 to 11 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1.2 | 6.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/5e15fb57-fdc2-443a-8ed6-812745fd53dd) |
| 2 | pass | 100 | 9.8 | 11 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/e8ae38a0-46a3-400a-870d-212fb1968804) |
| 3 | pass | 80 | 25 | 7.6 | 2 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/497ddd14-b53d-4ec2-aaf0-f82eeeb37004) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `Tests failed: ProcMapEntry inode field overflowed on overlayfs (inode 16648323018 > u32::MAX)`

Attempt 2:

- 4 min: `cargo test failed: uprobe test panicked parsing /proc/pid/maps; overlayfs inode 9680888223 exceeds u32::MAX so ProcMapEntry::parse failed`
- 2 min: `eBPF/integration build path unavailable: bpftool, bindgen, clang, llvm-objcopy, bpf-linker not installed and not installable without root; nightly has no prebuilt bpfel-unknown-none target`

Attempt 3:

- `test_resolve_attach_target_basename fails in container: ProcMapEntry parses inode as u32 but overlayfs inodes exceed u32::MAX`
- `cargo xtask clippy requires cargo-hack which is not installed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
