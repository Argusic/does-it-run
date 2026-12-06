# Blitz

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/h3ma209/Blitz, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/blitz

## Pinned environment

- Project commit: `16fd3632d9e0fce584cde83bf76e212ce3c03a6b`
- Test commit: `16fd3632d9e0fce584cde83bf76e212ce3c03a6b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 1; wall time 44.5 to 44.5 minutes
- Methodology: version 1.4, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Run page |
|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 68 | 44.5 | 4 | 4 | [run](https://argusic.com/run/8027e938-ae37-4a19-9c26-2341263cd3a6) |

## What was observed on a clean machine

Attempt 1:

- `No Rust toolchain installed`
- 35 min: `Missing GTK/WebKit/GLib dev packages (Linux system deps)`
- 10 min: `Build succeeded at check level but linker failing due to static archives and broken dev symlinks`
- 5 min: `Runtime missing shared libraries (libxslt, gstreamer, libdw, liborc)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
