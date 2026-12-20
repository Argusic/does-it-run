# xiaozhi-esp32-server

**Verdict: runs with mocks.** Argusic Score 90.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/xinnan-tech/xiaozhi-esp32-server, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/xiaozhi-esp32-server

## Pinned environment

- Project commit: `788f5301fdd60cc3a8ef74025bfeece9b82b94ce`
- Test commit: `788f5301fdd60cc3a8ef74025bfeece9b82b94ce`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 3; wall time 7.2 to 11.7 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 7 | 7.2 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/c06bfd40-162f-42b8-b8ae-34ef20f06550) |
| 2 | pass with mocks | 87 | 11 | 11.7 | 4 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/5ffc9112-710b-41c8-8043-1a045b220af0) |
| 3 | pass with mocks | 92 | 3 | 9.1 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/5cd9e1b5-b7e4-4f16-9843-76d1e2f7042b) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `anyio pytest plugin conflicts with pytest-asyncio, causing AttributeError on async test collection`
- 1 min: `Empty data/.config.yaml causes NoneType error when loader calls .get() on yaml.safe_load result`
- `Java 21 and Maven not installed; manager-api Java component cannot build`

Attempt 2:

- 3 min: `Python externally-managed environment blocked pip install`
- 4 min: `edge_tts installed in venv bypassed conftest mock layer, made real websocket call to Microsoft`
- 1 min: `pytest-asyncio/anyio conflict caused collection error on test_current_time.py (freezegun markers not parsed)`
- `Java/Maven not available - cannot run manager-api tests`

Attempt 3:

- 2 min: `anyio 4.16.0 pytest plugin crashes during test collection (AttributeError: 'function' object has no attribute 'inner_test')`
- 2 min: `TTS test_tts_text_to_speak_writes_file makes real edge_tts network calls via aiohttp (not intercepted by httpx mock)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
