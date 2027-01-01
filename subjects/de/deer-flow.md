# deer-flow

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/bytedance/deer-flow, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/deer-flow

## Pinned environment

- Project commit: `3a86278047d230326214e20bd64fceb3156d434e`
- Test commit: `3a86278047d230326214e20bd64fceb3156d434e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 31.3 to 62.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 61.7 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/686691bf-5329-43e0-a397-8cc36eef8ee4) |
| 2 | pass | 100 | 2 | 62.3 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/60ff7aff-a589-4680-87a0-44268347d598) |
| 3 | pass | 100 | 31 | 31.3 | 7 | 7 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/0d476dfb-b796-4188-9a10-e3632cea823a) |

## What was observed on a clean machine

Attempt 1:

- `Missing prerequisite: nginx not available (no root in container)`
- 1 min: `Pre-installed Node.js 18.19.1 is below the required 22+`
- `Flaky concurrency test: test_concurrent_checkpointer_getter_creates_one_instance times out intermittently`
- `No LLM models configured in config.yaml (fresh copy from template)`

Attempt 2:

- 1 min: `Node.js 18 pre-installed, project requires 22+`
- 1 min: `uv (Python package manager) not pre-installed`
- 1 min: `pnpm not pre-installed`
- 1 min: `config.yaml had agents_api.enabled=false causing test failure`
- 1 min: `No mock model in config caused test validation errors`

Attempt 3:

- 5 min: `Test test_stream_abandoned_generator_cleanup_stays_inside_trace_binding fails - generator.close() does not propagate trace context to inner generator's finally block`
- 5 min: `No API keys/LLM models configured in config.yaml`
- 3 min: `Node.js v18 installed by default, requires v22+`
- 1 min: `uv (Python package manager) not found`
- 1 min: `pnpm not found`
- 3 min: `nginx not found`
- 3 min: `Frontend rstest suite requires running dev server (ECONNREFUSED localhost:3000)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
