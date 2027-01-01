# octop-harness

**Verdict: runs.** Argusic Score 94.9 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/TencentCloud/octop-harness, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/octop-harness

## Pinned environment

- Project commit: `babbe2f6ae561a49314e8929995f49ec5df17363`
- Test commit: `babbe2f6ae561a49314e8929995f49ec5df17363`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 5.6 to 28.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1 | 5.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/41ac5aa1-c5b8-4b33-aaf7-a3d243851905) |
| 2 | pass with mocks | 89.78 | 2 | 28.9 | 9 | 8 | standard | not yet reviewed | [run](https://argusic.com/run/4a87cede-6026-489e-b4f8-5c9212f98be9) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `pytest-asyncio 1.5.0 requires asyncio_default_fixture_loop_scope config`
- 3 min: `acp 1.1.0 missing start_tool_call/text_block/update_agent_message etc helper functions`
- 5 min: `test_memory_call_policy monkeypatch on httpx.Client.send has no effect because SDK uses httpx2.Client`
- 2 min: `_is_transient() in llm_client.py only checks httpx.TimeoutException/httpx.NetworkError, not httpx2 equivalents`
- 3 min: `test_skill_filter mock SimpleNamespace missing format_skills_locations attribute required by deepagents 0.7.49`
- 1 min: `langgraph 1.3.3 astream_events(version=v3) deprecation warning treated as error by pytest filterwarnings`
- `checkpoint_durability tests comparing async vs exit persistence modes yield different checkpoint row counts with langgraph 1.3.3`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
