# k-graph-saas

**Verdict: runs.** Argusic Score 93.5 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/KrisWuli006/k-graph-saas, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/k-graph-saas

## Pinned environment

- Project commit: `e40a79ece07d5d82d11d9f57e351253c7e0ab8a9`
- Test commit: `e40a79ece07d5d82d11d9f57e351253c7e0ab8a9`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 12.3 to 13 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 8 | 12.3 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/19def056-8891-4aec-866e-476a523ba69e) |
| 2 | pass | 95 | 8 | 13 | 4 | 3 | standard | reviewed on 2026-12-28 | [run](https://argusic.com/run/313a68dc-eb80-4f3b-acb4-9488df91a067) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Frontend unit tests cannot run: Node.js 18.19.1 lacks crypto.hash (needs Node 22+). Vite 8 and rolldown 1.2.5 require it.`
- 1 min: `Docs site cannot build: same crypto.hash missing in Node 18.19.1. Vitepress 1.6.4 + @vitejs/plugin-vue 6 uses crypto.hash via Vite 7.`
- `Docker-based services (PostgreSQL, Redis, Neo4j, Milvus, MinIO, etc.) not available , Docker is not installed in this container.`

Attempt 2:

- `Docker not available , cannot start full stack (PostgreSQL, Redis, Neo4j, Milvus, MinIO)`
- 2 min: `System Node.js v18.19.1 too old for frontend build toolchain (rolldown requires Node 22+)`
- 3 min: `Frontend unit tests: 453 passed, 586 failed , rolldown native binding and pre-existing failures unrelated to environment`
- `Backend API server cannot start without backing services (requires PostgreSQL, Redis, etc.)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
