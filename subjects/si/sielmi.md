# sielmi

**Verdict: runs.** Argusic Score 71.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Agions/sielmi, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/sielmi

## Pinned environment

- Project commit: `bcade7291199d5311c7eebef4bad38c0f2c84842`
- Test commit: `bcade7291199d5311c7eebef4bad38c0f2c84842`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 6 to 13.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 13 | 13.2 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/0168601a-5eb9-4fa4-a40c-16d3c503443d) |
| 2 | fail | 43.33 | 5 | 6 | 3 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/b49b0e89-8592-4003-a127-396d4203d161) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `System GTK/GLib/WebKit development headers (.pc files and C headers) missing for Tauri 2 compilation on Linux`
- 4 min: `Missing runtime shared libraries for WebKit (libxslt, libgstreamer, libharfbuzz-icu, libwayland-server, etc.)`
- 3 min: `WebKit subprocess binaries at hardcoded path /usr/lib/x86_64-linux-gnu/webkit2gtk-4.1/ not accessible (directory requires root to create)`
- 1 min: `Node.js v18.19.1 too old for dependency engine requirement (needs ^22)`

Attempt 2:

- 1 min: `Node.js 18.19.1 too old , project requires ^22.22.2 || ^24.15.0 || >=26.0.0; pnpm install emitted 38 engine warnings`
- 1 min: `pnpm did not resolve @tailwindcss/oxide-linux-x64-gnu optional native binding , vitest failed to load config`
- 2 min: `Tauri 2 backend cannot compile , missing system libraries: libwebkit2gtk-4.1-dev, libsoup-3.0-dev, libglib-2.0-dev, libgtk-3-dev (no root access in container)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
