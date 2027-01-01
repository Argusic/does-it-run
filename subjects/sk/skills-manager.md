# skills-manager

**Verdict: runs.** Argusic Score 90.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/xingkongliang/skills-manager, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/skills-manager

## Pinned environment

- Project commit: `5e217595fa4afc7ab4bab2c546849f8a7d4f9dc6`
- Test commit: `5e217595fa4afc7ab4bab2c546849f8a7d4f9dc6`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 5.3 to 16.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 39 | 16.1 | 3 | 3 | standard | reviewed on 2026-12-24 | [run](https://argusic.com/run/eac5df5a-6987-4f31-82bf-740862c4f7e8) |
| 2 | pass with mocks | 72 | 5 | 5.3 | 2 | 0 | standard | reviewed on 2026-12-24 | [run](https://argusic.com/run/f968e50a-1f57-4e3e-bbb2-2d6381d5546f) |
| 3 | pass | 100 | 4.5 | 6.2 | 4 | 4 | standard | reviewed on 2026-12-24 | [run](https://argusic.com/run/f264c71c-730a-43b7-8db6-f3ced4ad1381) |

## What was observed on a clean machine

Attempt 1:

- 20 min: `System library libglib2.0-dev not found in container; needed for Tauri build`
- 10 min: `System library libwebkit2gtk-4.1-dev not found; needed for Tauri build and runtime`
- `3 frontend tests timeout in AppContext.test.tsx due to fake timer incompatibility with Node.js 18; project requires Node.js 20+`

Attempt 2:

- 15 min: `Rust/Tauri backend cannot compile: missing system libraries glib-2.0, gtk-3, webkit2gtk-4.1 (pkg-config returns nothing). Cargo depends on them via the tauri crate, and cannot be installed without root.`
- 10 min: `3 flaky vitest tests in AppContext.test.tsx time out due to vi.useFakeTimers / vi.useRealTimers incompatibility with vitest 4.x - the afterEach hook hangs waiting on pending timers.`

Attempt 3:

- 1 min: `vi.useRealTimers() hangs inside afterEach hooks due to vitest v4 incompatibility with Node 18.19.1`
- 1 min: `Three AppContext tests timeout at default 5000ms vitest limit because advanceTimersByTimeAsync interacts slowly with complex React render cycles on Node 18`
- `Vite dev server cannot start: crypto.hash not available in Node 18.19.1 (Vite 7 requires Node 20.19+)`
- `Rust/cargo not installed in container; Tauri desktop app and Rust CLI cannot be built`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
