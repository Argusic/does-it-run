# mesa

**Verdict: runs with mocks.** Argusic Score 56 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/biantsh/mesa, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/mesa

## Pinned environment

- Project commit: `b8fc4f70051cf3bc53c7c2b177e65222055252c8`
- Test commit: `b8fc4f70051cf3bc53c7c2b177e65222055252c8`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 8.8 to 41.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | 42 | 41.7 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/67378807-2875-40e4-81ca-2199ec38567a) |
| 2 | pass with mocks | 92 | 15 | 8.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/86bc1d3a-67ad-4e5f-81a2-884234dddbe2) |

## What was observed on a clean machine

Attempt 1:

- `Node.js v18.19.1 installed instead of required v24`
- `Build system packages missing: libwebkit2gtk-4.1-dev, libgstreamer1.0-dev, libgstreamer-plugins-base1.0-dev, libayatana-appindicator3-dev, libvulkan-dev, libheif-dev, librsvg2-dev (no root)`
- `ONNX Runtime build fails: git submodule cloning (emsdk) and heavy C++ build exceed container memory/time`
- 3 min: `Rust toolchain not pre-installed`

Attempt 2:

- 5 min: `Tauri backend requires system dev libraries (libglib2.0-dev, libwebkit2gtk-4.1-dev, libgtk-3-dev, libgstreamer1.0-dev, libayatana-appindicator3-dev, libvulkan-dev) that cannot be installed without root`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
