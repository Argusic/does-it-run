# SurfSense

**Verdict: runs.** Argusic Score 77.6 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/MODSetter/SurfSense, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/surfsense

## Pinned environment

- Project commit: `176aed261a24a85d217538960e91c59746561bd2`
- Test commit: `176aed261a24a85d217538960e91c59746561bd2`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 20 to 59.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 46 | 22 | 21.2 | 5 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/4930d3d7-cd53-486b-844c-69c917b969b8) |
| 2 | pass | 86.67 | 8 | 20 | 3 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/8adefa42-1b07-4621-a802-a1aceabea8ac) |
| 3 | pass | 100 | 44 | 59.5 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/717522a0-526b-4f2b-b27a-91b229eb787c) |

## What was observed on a clean machine

Attempt 1:

- 8 min: `Node.js v18 installed but surfsense_web requires 24.x; pnpm install failed for @rocicorp/zero-sqlite3 due to missing readline/readline.h`
- 1 min: `uv not installed`
- 1 min: `pnpm not installed (npm install -g rejected by OS permissions)`
- 2 min: `Backend Config class fails at module level: AutoEmbeddings.get_embeddings(None)`
- `SDK test expects 'Connection refused' but kernel returns 'Cannot assign requested address'`

Attempt 2:

- 1 min: `surfsense_backend tests fail without EMBEDDING_MODEL env var (AutoEmbeddings.get_embeddings(None) fails)`
- 3 min: `surfsense_web (Next.js) needs Node 24.x but only 18.19.1 is available; @rocicorp/zero-sqlite3 native module fails to compile`
- 2 min: `plugins/remote/host test_scaling.py, test_progress.py, test_results.py, test_plugin_lifespans.py hang (need browser/scraping infra)`

Attempt 3:

- 3 min: `EMBEDDING_MODEL env var not set; config import fails at class body level in app/config/__init__.py`
- 12 min: `pnpm install fails: @rocicorp/zero-sqlite3 build shell target needs libreadline-dev (C header readline/readline.h) and rl_attempted_completion_function symbol`
- `5 web unit tests fail: .toSorted() not available in Node.js v18; project expects Node.js 24.x`
- `Backend requires PostgreSQL and Redis to run; cannot launch full server in container without those services`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
