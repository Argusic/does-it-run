# ha-integration

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/panel-assistant/ha-integration, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/ha-integration

## Pinned environment

- Project commit: `05e053be23f48f58887c47b0d286b737e6377945`
- Test commit: `05e053be23f48f58887c47b0d286b737e6377945`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 66.6 to 69.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 35 | 69.9 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/5912f83e-168f-43f0-bae5-868366fbb0aa) |
| 2 | pass | 100 | 15 | 66.6 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/4917f96d-7b8d-44b5-a3ab-7a21971732f0) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Python 3.14 not in container, needed for project requires-python >=3.14.2`
- 10 min: `HA 2026.8.3 not available on PyPI for Python 3.12 (only 2025.1.4 available)`
- `Except syntax: Python 3.14 PEP 758 allows unparenthesized except A, B: but older Python requires parentheses`
- 5 min: `Missing HA component dependencies: hass_frontend, haffmpeg, pyspeex_noise, pymicro_vad, turbojpeg`
- `2 pre-existing test failures`

Attempt 2:

- 2 min: `Package requires python>=3.14 but system has 3.12`
- 5 min: `Missing HA dependencies: hassil, home-assistant-intents, ha-ffmpeg, pymicro-vad, pyspeex_noise, PyTurboJPEG, home-assistant-frontend`
- 8 min: `Full suite in single pytest invocation hangs (test_transport.py takes ~30s+ alone; combined >6000 tests stalls)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
