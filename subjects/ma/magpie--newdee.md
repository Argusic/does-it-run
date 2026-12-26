# magpie

**Verdict: runs.** Argusic Score 75 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/newdee/magpie, licensed NOASSERTION, written in Rust.

Evidence and recordings: https://argusic.com/run/26fed1bb-4945-4b96-b747-54f1604f89dc

## Pinned environment

- Project commit: `e9e5f3be83581d63f26d412a4831bf4ae609bbfc`
- Test commit: `e9e5f3be83581d63f26d412a4831bf4ae609bbfc`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 17.6 to 42.5 minutes
- Methodology: version 1.7, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 50 | 17 | 17.6 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/26fed1bb-4945-4b96-b747-54f1604f89dc) |
| 2 | pass | 100 | 41 | 42.5 | 9 | 9 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/107b38df-542c-4e11-91ad-0952dc344d1b) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Missing system dev packages (libwebkit2gtk-4.1-dev, libgtk-3-dev, and ~30+ transitive -dev packages) required for Tauri build`
- 1 min: `ONNX runtime download failed: fetch-onnxruntime.sh got 404 from GitHub releases for v1.28.2`
- 3 min: `WebKit child process path /usr/lib/x86_64-linux-gnu/webkit2gtk-4.1/WebKitNetworkProcess hardcoded; cannot write to /usr/lib without root`
- 3 min: `Runtime library dependencies (libxslt, libgstreamer, etc.) missing from system`

Attempt 2:

- 2 min: `No Rust toolchain installed`
- 1 min: `No pnpm package manager`
- 3 min: `Microsoft ONNX Runtime v1.28.2 release assets return 404 (GitHub repo made private due to supply-chain incident)`
- 12 min: `WebKit2GTK and GTK3 dev libraries not available (no root access to apt-get install)`
- 6 min: `Missing 15+ shared libraries at runtime (libxslt, libgstreamer, libayatana-appindicator, libxdo, libdbusmenu, libenchant, etc.)`
- 8 min: `WebKitNetworkProcess/WebKitWebProcess path hardcoded to /usr/lib/x86_64-linux-gnu/webkit2gtk-4.1/`
- 2 min: `EGL_BAD_PARAMETER from staging GL libraries (older Mesa version in debs)`
- 5 min: `WebKit injected bundle path hardcoded to /usr/lib`
- 1 min: `File watcher 'Too many open files (os error 24)'`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
