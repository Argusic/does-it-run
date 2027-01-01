# Claude-Cage

**Verdict: runs.** Argusic Score 94.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Lee-xeo/Claude-Cage, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/claude-cage

## Pinned environment

- Project commit: `b598e2ee1c90145bd294bd9643f0196a6a96717f`
- Test commit: `b598e2ee1c90145bd294bd9643f0196a6a96717f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 17.7 to 28.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 17 | 28.7 | 6 | 6 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/90766e48-b9e2-424d-b4f5-18237c90361b) |
| 2 | pass with mocks | 92 | 17 | 17.7 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/3c647ac9-881f-4653-a2f4-60ed19f44f1b) |
| 3 | pass with mocks | 92 | 15 | 19.4 | 6 | 6 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/e485f9f8-fc01-4ae0-aa7a-eb691b59fae8) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Go 1.26.10 not installed in container`
- 1 min: `Node.js v18 too old for Vite 8 (requires ^20.19.0)`
- 1 min: `uv tool missing (prepare-vnc.mjs requires 'uv run python')`
- 1 min: `UI web assets not built (internal/workbench/web/ empty)`
- 1 min: `/usr/bin/ssh not found (code hardcoded path)`
- `ssh-keygen not found (needed by vm tests)`

Attempt 2:

- 1 min: `Go compiler not found`
- 1 min: `Node.js v18 too old for Vite 8 (requires ^20.19.0 || >=22.12.0)`
- 1 min: `ui/scripts/prepare-vnc.mjs calls 'uv run python' but uv is not installed`
- 3 min: `ssh-keygen binary not found in container; 10 vm tests fail`

Attempt 3:

- 2 min: `Go compiler not found`
- 2 min: `Node.js 18 too old for UI build (Vite 8 requires >=20.19)`
- 1 min: `uv not found for UI build script`
- 2 min: `Web UI assets (embed.FS pattern web/*) missing`
- 1 min: `ssh-keygen not found for internal/vm tests`
- 2 min: `/usr/bin/ssh not found for workbench SSH dialer`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
