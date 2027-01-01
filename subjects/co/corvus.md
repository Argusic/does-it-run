# corvus

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/corvus-gateway/corvus, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/corvus

## Pinned environment

- Project commit: `9e36985dbbed18614d3afb455970f54da78ed323`
- Test commit: `9e36985dbbed18614d3afb455970f54da78ed323`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4.4 to 7.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 6 | 7.2 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/845f0a2f-2e89-4d6f-a1de-0a3aa7f1998f) |
| 2 | pass | 100 | 8 | 4.4 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/5670ea2d-6b56-4260-a5ec-dca54f793e33) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go binary not found in environment (needed go1.26.12)`
- 1 min: `Node.js v18 too old for Vite 8 / rolldown (needs ^20.19.0 || >=22.12.0)`

Attempt 2:

- 3 min: `System Node.js v18 is too old for the web build (needs >=20.19.0 or >=22.12.0)`
- 2 min: `Go not installed on system`
- `Luajit not available for Lua gateway tests (requires root for apt install)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
