# xiadown

**Verdict: runs with mocks.** Argusic Score 71 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/arnoldhao/xiadown, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/xiadown

## Pinned environment

- Project commit: `c8e33101987f123dd8d8504a3ec15bd296d69e13`
- Test commit: `c8e33101987f123dd8d8504a3ec15bd296d69e13`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, run with mocked services
- Valid runs: 2; wall time 11.2 to 46.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 50 | 22 | 46.5 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/38fd2d8c-1ff5-4b14-b7eb-44fb192b9c23) |
| 2 | pass with mocks | 92 | 18 | 11.2 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/2d640884-6af0-4089-b585-aabd7e9f68d1) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Go 1.25.12+ not found`
- 1 min: `Bun not found`
- 5 min: `go-json-experiment/json@v0.0.0-20251027170946 fails to build: references json.SkipFunc and json.DiscardUnknownMembers not in std encoding/json`
- `Missing system dev libraries (glib-2.0, gtk4, webkitgtk-6.0, libsoup-3.0, gio-2.0)`
- `IPv6 loopback [::1] unavailable in container`
- `Missing frontend bindings (bindings/ empty) and Wails CLI`

Attempt 2:

- 8 min: `IPv6 disabled in container caused 4 libraryserver tests to fail; fixed test helpers to probe IPv6 availability before adding ::1 endpoints`
- 5 min: `Presentation layer requires GTK4 and WebKitGTK development headers (pkg-config: gtk4, webkitgtk-6.0, glib-2.0, gio-2.0, libsoup-3.0) which require root to install`
- 4 min: `Missing Wails bindings (frontend/bindings/) - need wails3 CLI to generate, which itself needs GTK4/WebKit dev headers`
- 1 min: `Node.js v18 installed but project requires v24+; bun 1.4.5 installed via npm (project wants 1.3.5)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
