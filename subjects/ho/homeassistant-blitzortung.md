# homeassistant-blitzortung

**Verdict: runs.** Argusic Score 92.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/mrk-its/homeassistant-blitzortung, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/homeassistant-blitzortung

## Pinned environment

- Project commit: `2c3b4a35438c616259ad943ee8bfd3eee56deb87`
- Test commit: `2c3b4a35438c616259ad943ee8bfd3eee56deb87`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 4.3 to 34.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 93.33 | 32 | 34.4 | 3 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/2e1ef791-74a1-417a-be7b-b4887f002482) |
| 2 | pass with mocks | 92 | 2.5 | 4.3 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/9f0df69f-7b9e-46c1-b68a-8e6d30e75969) |

## What was observed on a clean machine

Attempt 1:

- 8 min: `Container only had Python 3.12 but requirements need 3.13/3.14; initial pip install failed for pytest-homeassistant-custom-component==0.13.366`
- 5 min: `ws-client crashed on Python 3.14: asyncio.get_event_loop() with no running loop raises RuntimeError`
- 45 min: `Upstream blitzortung websocket stream: ws-client's LZW decoder cannot decode current server frames (ws3/ws7 return HTTP 502; ws1/ws8 serve frames in an encoding the pinned client code doesn't parse); also blitzortung.ha.sed.pl:1883 closes T`

Attempt 2:

- 2.5 min: `pytest-homeassistant-custom-component==0.13.366 requires Python >=3.14, only Python 3.12 available in container`
- 1 min: `ImportError: cannot import name 'RepairsFlowResult' from homeassistant.components.repairs`
- 1 min: `ImportError: cannot import name 'AddConfigEntryEntitiesCallback' from homeassistant.helpers.entity_platform`
- 0.5 min: `AttributeError: 'BlitzortungConfigFlow' object has no attribute 'async_update_and_abort'`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
