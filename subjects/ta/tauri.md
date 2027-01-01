# tauri

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/tauri-apps/tauri, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/tauri

## Pinned environment

- Project commit: `ec70e832225c8374167a642e6ac6a38f14327a82`
- Test commit: `ec70e832225c8374167a642e6ac6a38f14327a82`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 1; wall time 11.1 to 11.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 11 | 11.1 | 3 | 3 | standard | reviewed on 2026-12-31 | [run](https://argusic.com/run/2ffbe73b-aa4c-4a0a-b327-d5c76ac25f66) |

## What was observed on a clean machine

Attempt 1:

- `Missing system -dev packages (libglib2.0-dev, libgtk-3-dev, libwebkit2gtk-4.1-dev) , cannot build tauri core crate or tauri-runtime-wry, only CLI and utility crates`
- `Test save_keypair_refuses_to_overwrite_without_force failed with assertion error 436 vs 420 on file permission check , environment-specific umask issue (umask 0002 vs expected 0022)`
- 2 min: `@tauri-apps/api build failed with Node.js 18 due to regex /v flag support (Node 20+ required)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
