# Antigravity

**Verdict: runs with mocks.** Argusic Score 61 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/loysger/Antigravity, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/antigravity

## Pinned environment

- Project commit: `76fbd681f3c8dc1d8a00761c6d991a98f8af5995`
- Test commit: `76fbd681f3c8dc1d8a00761c6d991a98f8af5995`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, run with mocked services
- Valid runs: 2; wall time 2.8 to 13.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 30 | 5 | 2.8 | 2 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f9e7a20f-54cb-4417-9a77-ea038f970c48) |
| 2 | pass with mocks | 92 | 14 | 13.3 | 7 | 7 | standard | not yet reviewed | [run](https://argusic.com/run/ca60dcb4-b7ec-4645-9ccb-fd39e9eb4807) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Vite 7 requires Node.js >=20.19 but Node 18.19.1 is available. Build succeeds with warning; dev server fails with crypto.hash error.`
- 5 min: `Tauri Rust backend cannot compile: missing system packages libwebkit2gtk-4.1-dev, libgtk-3-dev, libglib2.0-dev, libsoup-3.0-dev (need root apt install).`

Attempt 2:

- 2 min: `Rust/Cargo not installed`
- 5 min: `Missing system -dev libraries (glib, gtk, webkit2gtk, etc.) for Tauri build`
- 1 min: `Dangling .so symlinks in extracted sysroot`
- 1 min: `Missing libappindicator3/libayatana-appindicator3 for tray icon`
- 1 min: `Missing dbus-launch for session bus`
- 1 min: `Missing libayatana-ido3`
- 2 min: `WebKit subprocess and injected bundle hardcoded to /usr/lib/x86_64-linux-gnu/webkit2gtk-4.1/`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
