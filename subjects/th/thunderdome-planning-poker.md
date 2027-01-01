# thunderdome-planning-poker

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/StevenWeathers/thunderdome-planning-poker, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/thunderdome-planning-poker

## Pinned environment

- Project commit: `490e92cfa5c865422342faa4e77cd55998b104de`
- Test commit: `490e92cfa5c865422342faa4e77cd55998b104de`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 9.5 to 23.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 7 | 23.4 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/d2a8b86b-2099-4c43-be2e-56198406f871) |
| 2 | pass with mocks | 92 | 10 | 9.5 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/c5ec12d7-febb-4077-9699-58ccae46ec86) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Go binary not found in system PATH`
- 1 min: `Node.js 18.19.1 too old for Vite 8 (requires >=22.12.0)`
- 2 min: `PostgreSQL 17 not available as system package (no root)`
- 1 min: `Postgres 'thor' user lacked CREATEDB privilege for DB integration tests`

Attempt 2:

- 2 min: `Go 1.27 not available in apt (max 1.26); Node 18 (v18.19.1) too old for Vite 8 which requires Node 20+`
- 1 min: `Playwright browser missing for UI component tests`
- `PostgreSQL not available (no apt, no Docker, no root)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
