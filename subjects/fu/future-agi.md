# future-agi

**Verdict: runs with mocks.** Argusic Score 75.8 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/future-agi/future-agi, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/future-agi

## Pinned environment

- Project commit: `ec05d596da5627bf844cc22640790a2f85d6a48b`
- Test commit: `ec05d596da5627bf844cc22640790a2f85d6a48b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 3; wall time 24.9 to 50.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 49 | 50.2 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/e29d078a-c6ee-4dc2-994f-6cf3c840e464) |
| 2 | fail | 43.33 | 45 | 41.3 | 3 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/59ba1caa-6ac6-4c9d-a03c-9d05aea9c77c) |
| 3 | pass with mocks | 92 | 18 | 24.9 | 4 | 4 | standard | reviewed on 2026-12-26 | [run](https://argusic.com/run/3c907556-ff02-4719-a74a-6851c3b40ddc) |

## What was observed on a clean machine

Attempt 1:

- `No Docker daemon available - required for the standard install (docker compose)`
- `Node.js v18.19.1 installed, but frontend requires >=22.18.0`
- `Frontend test: 1 performance test fails with timing flake - expected duration <200ms but got ~365ms in this container`
- `Backend tests require Docker-based test infrastructure (PostgreSQL, ClickHouse, Redis, MinIO via docker-compose.test.yml) - cannot run without it`

Attempt 2:

- `Docker is required for standard install (docker compose) but not installed in container`
- `Frontend npm install requires --legacy-peer-deps due to react-data-grid peer dependency on react@^19.2 (installed react@18.3.1)`
- `Backend test dep 'av==14.4.0' failed to build (needs system ffmpeg/libav headers)`

Attempt 3:

- `Docker daemon not available in container`
- 5 min: `Node.js v18 ships with container, frontend requires >=22.18`
- `Python package 'av' requires ffmpeg 7 dev headers at build time; only ffmpeg 6 runtime is installed`
- 2 min: `Frontend npm install has peer dependency conflict (react-data-grid requires react 19)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
