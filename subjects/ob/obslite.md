# ObsLite

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/25Dark25/ObsLite, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/obslite

## Pinned environment

- Project commit: `38a8c7c75c40a878aa5476aee4e54f08ff7d5318`
- Test commit: `38a8c7c75c40a878aa5476aee4e54f08ff7d5318`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 13.5 to 17.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 13 | 13.5 | 13 | 13 | standard | not yet reviewed | [run](https://argusic.com/run/0c227988-6c1e-46b2-bc0e-00e62631775c) |
| 2 | pass | 100 | 8 | 17.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/8fdb3c65-1748-4b45-9fae-c760163aadd7) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `No Rust toolchain installed (rustc, cargo not found)`
- 1 min: `Missing glib-2.0.pc (pkg-config)`
- 0.5 min: `Missing libpcre2-8.pc (glib Requires.private)`
- 0.5 min: `Missing mount.pc, libselinux.pc (gio Requires.private)`
- 0.3 min: `Missing libffi.pc (gobject Requires.private)`
- 0.5 min: `Missing libdw.pc, libelf.pc, zlib.pc, liblzma.pc, libzstd.pc (gstreamer dependencies)`
- 0.3 min: `Missing orc-0.4.pc (gstreamer-video Requires.private)`
- 0.3 min: `Missing libblkid.pc, libsepol.pc (mount/libselinux transitive deps)`
- 0.5 min: `Linker (rust-lld) could not find .so files from custom path`
- 0.3 min: `Missing liborc-0.4.so.0 at runtime`
- 0.3 min: `Missing libdw.so.1 at runtime`
- 0.5 min: `No D-Bus session bus running (portal crate needed it)`
- 1 min: `Missing GStreamer plugin elements (appsrc, fakesrc, identity, x264 encoder) in tests`

Attempt 2:

- 1 min: `Rust toolchain not installed`
- 5 min: `Missing GStreamer/GLib development packages (no root access)`
- 2 min: `Missing GStreamer runtime plugins (appsrc, videotestsrc elements)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
