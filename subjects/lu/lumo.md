# lumo

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/bubugx/lumo, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/lumo

## Pinned environment

- Project commit: `05ffa949479c7ceb4adcdf77aa4d7e78ec38db41`
- Test commit: `05ffa949479c7ceb4adcdf77aa4d7e78ec38db41`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3.7 to 4.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 37 | 4.4 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/4a0dc1a7-7d27-48ec-8a3e-9ce3d9fd8058) |
| 2 | pass | 100 | 1.5 | 3.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/62565eef-ee1f-422b-9b47-eb325004b015) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `System Node.js is v18.19.1 but project requires >=22.13.0`
- 1 min: `pnpm not installed on system`
- `7 script-level tests failed (desktop plugin build, editor layout, mobile icons) due to missing Rust, Tauri desktop, Playwright browser, and Expo toolchain in container`
- `Desktop build (vite) ran out of memory (OOM)`

Attempt 2:

- `editor-webview-layout.test.mjs: 5 tests fail - browserType.launch: Chromium distribution 'chrome' is not found at /opt/google/chrome/chrome`
- `mobile-icons.test.mjs: 1 test fails - same Chromium not found error`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
