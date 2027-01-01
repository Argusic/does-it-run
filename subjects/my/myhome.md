# MyHOME

**Verdict: runs with mocks.** Argusic Score 86 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/OpenWebNet-HA/MyHOME, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/myhome

## Pinned environment

- Project commit: `385d744c8970f087dc4acf3ada7b13a7582ff25b`
- Test commit: `385d744c8970f087dc4acf3ada7b13a7582ff25b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, run with mocked services
- Valid runs: 2; wall time 20.7 to 30.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 80 | 15 | 20.7 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/1b3c06f0-d153-4cd7-bef3-7a3aebc657ad) |
| 2 | pass with mocks | 92 | 10 | 30.8 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/f4094df2-73d9-4f2e-83d3-ec9732cef076) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Container has Python 3.12.3 but project requires Python >=3.14 and HA >=2026.8.0`
- 5 min: `Home Assistant 2026.8.0 not on PyPI; only HA 2025.1.4 available for Python 3.12`
- 10 min: `Missing HA API symbols: RepairsFlowResult, ConfigSubentryFlow, OptionsFlowWithReload, ChildDeviceEntry, AddConfigEntryEntitiesCallback, async_register_platform_entity_service, entity_device_classes arg, via_device_id arg`
- 1 min: `Missing test dependency: probatio module`

Attempt 2:

- 3 min: `System Python 3.12.3 is incompatible with project requires-python >=3.14`
- 4 min: `HA 2026.12+ requires Python >=3.14.2, but pip installed 2025.1.4 on Python 3.12 which lacked RepairsFlowResult`
- 1 min: `pip build for ciso8601, lru-dict, pymicro-vad, pyspeex-noise failed on Python 3.14 because clang is not installed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
