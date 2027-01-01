# opentypeless

**Verdict: runs with mocks.** Argusic Score 56 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/tover0314-w/opentypeless, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/opentypeless

## Pinned environment

- Project commit: `842f278191c39e22fa21efec347c750245c91170`
- Test commit: `842f278191c39e22fa21efec347c750245c91170`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, run with mocked services
- Valid runs: 2; wall time 5.4 to 14.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 5.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/0a2489b0-7876-4289-a418-e5bde2f888f5) |
| 2 | pass with mocks | 92 | 15 | 14.5 | 5 | 5 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/87e36945-e3e3-4ca8-97dc-4c963beaea63) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `System Node.js v18 is too old; Vite/vitest require Node.js 20+`
- 1 min: `Rust toolchain not installed`
- 10 min: `Missing Tauri system dependencies: glib-2.0, webkit2gtk-4.1, gtk+-3.0, libsoup-3.0, ALSA, dbus-1, xdo, GStreamer, etc.`
- 1 min: `rolldown native binding mismatch after switching Node.js versions`
- 1 min: `Runtime linking failed: missing .so symlinks for system libraries`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
