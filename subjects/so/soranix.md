# Soranix

**Verdict: runs with mocks.** Argusic Score 82.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/mixooo/Soranix, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/soranix

## Pinned environment

- Project commit: `f49ea3acb36a15139befe4abc5f39f032f901a2d`
- Test commit: `f49ea3acb36a15139befe4abc5f39f032f901a2d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 2; wall time 7.8 to 14.5 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 85.33 | 0.5 | 14.5 | 3 | 2 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/3ed8c914-9a30-4d13-a3a8-3f1e251b251f) |
| 2 | fail | 80 | 0.5 | 7.8 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/d35d2f1b-8836-4dfe-bf30-bae47270ba95) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Electron install.js uses require() on ES module @electron/get (needs Node.js >=22.12.0, have v18.19.1)`
- 1 min: `SUID sandbox helper binary not configured correctly in container`
- `App process exits after ~30s in headless container (likely X11 window-close propagation)`

Attempt 2:

- 6 min: `Node.js v18.19.1 is below Electron v45.2.1+wvcus requirement of Node >= 22.12.0; the install.js postinstall script fails because @electron/get is ESM-only`
- 1 min: `SUID sandbox helper is not configured correctly in container`
- 3 min: `GPU process crashes in headless Xvfb environment`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
