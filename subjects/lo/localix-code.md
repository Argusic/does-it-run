# localix-code

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/localixai/localix-code, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/localix-code

## Pinned environment

- Project commit: `93cf2b5a41e865784fcd9996e91afffa6027fa3b`
- Test commit: `93cf2b5a41e865784fcd9996e91afffa6027fa3b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 24.3 to 35.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 43 | 35.5 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/1dd4e451-0696-49f3-a813-b2e75d3cae19) |
| 2 | pass | 100 | 12 | 24.3 | 7 | 7 | standard | not yet reviewed | [run](https://argusic.com/run/b24c219d-4d95-45de-ae01-2615f95678e2) |

## What was observed on a clean machine

Attempt 1:

- 8 min: `Missing system -dev packages for GTK/GLib/WebKit (no root to install)`
- 2 min: `Missing Zig 0.17.x for ghostty-vt-sys build`
- 5 min: `Missing runtime .so symlinks for linker (libz, libxslt, libwebkit, etc.)`
- 5 min: `Missing runtime shared libraries at load time (libdw, liborc, gstreamer, ICU, etc.)`
- 1 min: `6 tests failed due to missing ssh-keygen`

Attempt 2:

- 1 min: `Rust toolchain not found`
- 1 min: `Zig 0.17.1 required for ghostty-vt-sys on Linux`
- 4 min: `Missing system -dev packages (webkit2gtk-4.1, GTK3, etc.)`
- 3 min: `Missing runtime .so files (libxslt, libgstreamer, libharfbuzz-icu, etc.)`
- 1 min: `Linker error: static libdbus-1.a linked instead of .so, missing systemd symbols`
- 1 min: `Missing ssh-keygen (needed by 6 localixd update tests)`
- 1 min: `Bun install failed: unzip not found`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
