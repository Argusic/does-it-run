# DashHub

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/alexistb2904/DashHub, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/dashhub

## Pinned environment

- Project commit: `cd0c63086773fdbd566b5f25556719198cb6f634`
- Test commit: `cd0c63086773fdbd566b5f25556719198cb6f634`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 6.6 to 14.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 14 | 14.1 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/3d7e7a53-bb0f-4004-990b-374097f39e39) |
| 2 | pass | 100 | 12 | 6.6 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/673105cd-9cb1-4eef-9845-40582c1183fb) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `test_network.py: container_gateway assertion failed because /.dockerenv exists in this environment`
- 3 min: `test_vision.py: _request_stdio crashes because subprocess sends {"stage": "started"} on startup before reading requests`
- 5 min: `web frontend build fails: Vite 8.4.0 requires node:util.styleText which is only available in Node.js >=21.7`

Attempt 2:

- 3 min: `Node v18 lacks node:util.styleText used by rolldown/Vite 8; pnpm install --frozen-lockfile with Node 22 via npx worked around it for build`
- `voicemeeter plugin fails to load on Linux (Windows only)`
- `D-Bus session bus not available in container (no desktop session)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
