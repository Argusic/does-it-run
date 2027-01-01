# cc-pane

**Verdict: runs.** Argusic Score 94.6 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/wuxiran/cc-pane, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/cc-pane

## Pinned environment

- Project commit: `c72de29357805aff2ee675eb047116f2ab77d849`
- Test commit: `c72de29357805aff2ee675eb047116f2ab77d849`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 56.2 to 60.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 97.14 | 62 | 60.3 | 7 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/0d24b289-3c52-47f5-8980-dbb5dc9fa7f0) |
| 2 | pass with mocks | 92 | 53 | 56.2 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/a72e9fd5-f919-442b-8062-22d4d90106e4) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Node.js v18 pre-installed, project requires v20+`
- 2 min: `Rust not found in environment`
- 3 min: `libdbus-1-dev system package missing - keyring crate needs it`
- 5 min: `libsystemd-dev missing - static link of libdbus-1.a fails on systemd symbols`
- `libwebkit2gtk-4.1-dev missing - Tauri 2 app crate (src-tauri) cannot compile`
- `Frontend build OOM with default node memory limit`
- 2 min: `cc-panes-ctl codex_handoff tests fail because binary not built with default full feature`

Attempt 2:

- 2 min: `Node.js v18 too old (required ^20.19.0 || ^22.12.0 || >=24.0.0)`
- 10 min: `Rust/Cargo not found`
- 1 min: `Cargo target dir ../cc-book-target resolves to root-owned /work/ directory, causing Permission denied`
- `Missing system libraries: libdbus-1-dev, libwebkit2gtk-4.1-dev, libjavascriptcoregtk-4.1-dev, libsoup-3.0-dev, libgtk-3-dev`
- `Full DOM test suite (800+ files in jsdom) exceeds per-command time budget`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
