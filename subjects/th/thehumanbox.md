# thehumanbox

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/1homsi/thehumanbox, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/thehumanbox

## Pinned environment

- Project commit: `082778be787b8ed610ff2d343740cf3d495dc2ba`
- Test commit: `082778be787b8ed610ff2d343740cf3d495dc2ba`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 13.7 to 54.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 110 | 54.3 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/711c5488-5b66-46cd-9f51-5fd4987b635c) |
| 2 | pass | 100 | 21 | 13.7 | 7 | 7 | standard | not yet reviewed | [run](https://argusic.com/run/71e27fb2-4f3a-490c-9d30-53294585d368) |

## What was observed on a clean machine

Attempt 1:

- 15 min: `wasm-pack out-dir resolved relative to crate dir, not CWD - WASM files ended up at crates/sim-core/apps/web/src/wasm/sim-core/ instead of apps/web/src/wasm/sim-core/`
- 2 min: `pnpm desktop install blocked by unapproved build script for electron-winstaller`
- 1 min: `Scalar and threaded WASM builds placed in nested subdirectories (scalar/scalar and sim-core-threads/sim-core-threads)`

Attempt 2:

- 2 min: `Old Node.js v18 (project needs >=24)`
- 2 min: `No Rust toolchain present`
- 1 min: `pnpm not found in PATH`
- `pnpm engine check warned about Node v18`
- 1 min: `pnpm approve-builds needed for electron-winstaller`
- 1 min: `Rolldown native binding for linux-x64 not installed by pnpm`
- 1 min: `wasm-pack not installed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
