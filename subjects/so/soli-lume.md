# soli-lume

**Verdict: could not verify.** Argusic Score 48 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Agions/soli-lume, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/soli-lume

## Pinned environment

- Project commit: `a0dd46f8bf341c500b70f7a03fcc88f438940b3e`
- Test commit: `a0dd46f8bf341c500b70f7a03fcc88f438940b3e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 6 to 13.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 50 | 12.5 | 13.7 | 7 | 7 | standard | not yet reviewed | [run](https://argusic.com/run/33e1ff12-e691-4869-8313-441a35a923af) |
| 2 | fail | 46 | 6 | 6 | 5 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/c5338ff7-81f2-4b25-985f-72f3a7a0b58e) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js 18 too old (needs ^22)`
- 0.5 min: `pnpm not installed`
- 0.5 min: `@tailwindcss/oxide-linux-x64-gnu native binary missing`
- 1 min: `Rust toolchain not installed`
- 5 min: `Missing system -dev packages (glib-2.0, gtk+3, webkit2gtk-4.1, etc.)`
- 2 min: `Missing runtime shared libraries (libxslt, gstreamer, etc.)`
- `WebKit subprocess path hardcoded to /usr/lib (no root)`

Attempt 2:

- 0.5 min: `Node.js v18.19.1 incompatible with packages requiring ^22.22.2`
- 1 min: `pnpm not available in PATH`
- 0.1 min: `pnpm approve-builds required for esbuild postinstall scripts`
- 0.5 min: `@tailwindcss/oxide native binding missing after initial install`
- `Tauri 2 desktop binary cannot compile: missing system development libraries (webkit2gtk-4.1-dev, glib-2.0-dev, gtk-3-dev, and 30+ transitive -dev packages)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
