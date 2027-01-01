# mijia-desktop

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ALittlePandaMan/mijia-desktop, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/mijia-desktop

## Pinned environment

- Project commit: `ae1d2f56b1416e1d8c50e365b695a626ef59afcb`
- Test commit: `ae1d2f56b1416e1d8c50e365b695a626ef59afcb`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 9.1 to 15.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 13 | 15.1 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/b245a376-35bc-4a47-803d-c890e2ba8c68) |
| 2 | pass | 100 | 10 | 9.1 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/c572ea23-831e-4ac5-99d2-426daa38035e) |

## What was observed on a clean machine

Attempt 1:

- `Tauri Rust backend requires GTK3, WebKit2GTK and X11 development packages missing on this Linux container (no root)`
- `Rust test binary linking failed: undefined symbol sd_listen_fds in libdbus-1 static archive (needs systemd dev)`
- `Full Tauri desktop binary cannot be built on Linux; targets Windows and requires WebKit2GTK native webview`

Attempt 2:

- 5 min: `crypto.randomUUID not available in vitest worker threads on Node 18`
- 15 min: `vi.useRealTimers() hangs in afterEach with vitest 5 on Node 18`
- 2 min: `CustomEvent is not defined in Node 18`
- 2 min: `TS2307 cannot find module node:crypto`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
