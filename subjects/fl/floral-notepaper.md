# floral-notepaper

**Verdict: runs.** Argusic Score 46.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Achilng/floral-notepaper, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/floral-notepaper

## Pinned environment

- Project commit: `69a43aef87d2d8fa90c7a7d929cd113941f1fde3`
- Test commit: `69a43aef87d2d8fa90c7a7d929cd113941f1fde3`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 2.4 to 56.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 56.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/e0af4ce6-945f-4e44-9fcf-b6cca1935d88) |
| 2 | fail | 20 | n/a | 20.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/82606228-5e39-40f4-8e56-b4eb848503cc) |
| 3 | pass | 100 | 14 | 2.4 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/f3c1281b-ecf5-4196-809b-77af76514730) |

## What was observed on a clean machine

Attempt 3:

- 6 min: `Node.js version in container (v18.19.1) is below the project's requirement (20+), causing vitest/vite to fail with 'styleText' SyntaxError and rolldown binding incompatibility`
- 10 min: `Rust toolchain was not installed in the container`
- 5 min: `Missing Linux -dev packages (libwebkit2gtk-4.1-dev, libgtk-3-dev, libayatana-appindicator3-dev, librsvg2-dev, libsoup-3.0-dev, and transitive deps like glib-2.0-dev) required for Tauri backend build; no root access available`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
