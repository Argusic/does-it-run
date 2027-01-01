# Blitz

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/h3ma209/Blitz, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/blitz

## Pinned environment

- Project commit: `16fd3632d9e0fce584cde83bf76e212ce3c03a6b`
- Test commit: `16fd3632d9e0fce584cde83bf76e212ce3c03a6b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 35 to 44.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 68 | 44.5 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/8027e938-ae37-4a19-9c26-2341263cd3a6) |
| 2 | pass | 100 | 47 | 35 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/78f7bae5-92e6-4eb7-aca4-fcce4275d896) |

## What was observed on a clean machine

Attempt 1:

- `No Rust toolchain installed`
- 35 min: `Missing GTK/WebKit/GLib dev packages (Linux system deps)`
- 10 min: `Build succeeded at check level but linker failing due to static archives and broken dev symlinks`
- 5 min: `Runtime missing shared libraries (libxslt, gstreamer, libdw, liborc)`

Attempt 2:

- 2 min: `Rust toolchain not installed`
- 35 min: `Missing glib-2.0.pc and dozens of other system dev libraries (no root/sudo)`
- 8 min: `Missing runtime .so files for webkit2gtk, libsoup, javascriptcoregtk, gstreamer, etc.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
