# opensky

**Verdict: runs.** Argusic Score 94.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/saadkamal/opensky, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/opensky

## Pinned environment

- Project commit: `e94a0f1e2f2aa6c7d9f093c74700654db13e12df`
- Test commit: `e94a0f1e2f2aa6c7d9f093c74700654db13e12df`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 1.4 to 2.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 15 | 2.7 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/89d3b928-ea6d-4ebf-872a-c3663495900b) |
| 2 | pass | 100 | 0.75 | 1.8 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/d8daad19-78b8-444b-b215-0af2112bc465) |
| 3 | pass with mocks | 92 | 5 | 1.4 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/99688e82-c2b4-45c2-965b-c622381dc156) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js v18.19.1 provided by system; project requires >=22.13.0`
- 1 min: `Electron SUID sandbox helper not owned by root (mode 4755) on this container`
- `D-Bus system bus socket not available in container`
- `xdotool not installed , CLI screen capture unavailable`

Attempt 2:

- 0.3 min: `Node.js v18.19.1 present but project requires >=22.13.0`
- 0.1 min: `Electron chrome-sandbox not setuid (container without root)`

Attempt 3:

- 1 min: `Container has Node.js 18.19.1 but project requires >=22.13.0`
- 0.5 min: `electron/chrome-sandbox not setuid root, smoke aborted with FATAL`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
