# knovum

**Verdict: runs.** Argusic Score 70 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/madebyzan/knovum, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/knovum

## Pinned environment

- Project commit: `aab2d0edf571d5b430981246f50b3ce36c7bf2bd`
- Test commit: `aab2d0edf571d5b430981246f50b3ce36c7bf2bd`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 7.3 to 28 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 7.3 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/3741c165-dfb7-4f60-bfe7-83cd9b12fc67) |
| 2 | fail | 40 | 28 | 28 | 2 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/8e67867c-ed92-40b8-a1b0-0e584ecb0487) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js v18.19.1 below minimum v22.13 required`
- 1 min: `pnpm corepack signature verification failed`
- 1 min: `pnpm engine-strict blocked install (node v22.22.0, packages required ^22.22.2)`
- 4 min: `Rust/Tauri build requires system -dev packages (glib-2.0, gtk-3, webkit2gtk, pango, cairo, libsoup)`

Attempt 2:

- 25 min: `Full Rust (Tauri) build fails on Linux: knovum-media-libraries and knovum-inference-libraries build.rs only support macOS and Windows targets, by design. knovum-inference-worker needs libclang for bindgen.`
- 2 min: `vue-tsc type checking (check:web phase) runs out of memory in this environment`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
