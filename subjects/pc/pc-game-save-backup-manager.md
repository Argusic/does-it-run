# pc-game-save-backup-manager

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/rust504/pc-game-save-backup-manager, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/pc-game-save-backup-manager

## Pinned environment

- Project commit: `e7bb3d2ddfd60e5a58a88859f2765803437ab7ee`
- Test commit: `e7bb3d2ddfd60e5a58a88859f2765803437ab7ee`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 7.9 to 39 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 15 | 39 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/093b4088-8e6a-43bc-81fe-d98782541a7f) |
| 2 | pass | 100 | 35 | 7.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/5085e530-849b-4df4-b18f-f6c9c3aa9d30) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Struct name 'pc-game-save-backup-manager' in Rust source code uses hyphens which are invalid identifiers`
- 1 min: `Hyphenated crate name in use statements throughout main.rs, cli.rs, gui.rs, examples/api.rs`
- 1 min: `Stale test assertion hash/size for wine-prefix/user.reg (expected 37 bytes/4a5b7e9d..., got 56 bytes/af257e29...)`
- 8 min: `Missing GTK3/GLib dev headers for GUI build (libgtk-3-dev, libglib2.0-dev not installed)`
- 3 min: `Linker cannot find GTK3 .so files with PKG_CONFIG_SYSROOT_DIR`

Attempt 2:

- 1 min: `Struct name 'pc-game-save-backup-manager' contains hyphens, invalid in Rust`
- 1 min: `Test expected wrong file size/hash for tests/wine-prefix/user.reg (expected 37 bytes, got 56)`
- 2 min: `Cannot build GUI/app binary on Linux: iced/gtk require system dev packages (libgtk-3-dev, libx11-dev, etc.) and no root access`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
