# HAIR

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/DAB-LABS/HAIR, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/hair

## Pinned environment

- Project commit: `69335b0ae5b355e19141b67e00e671e3686f2c6c`
- Test commit: `69335b0ae5b355e19141b67e00e671e3686f2c6c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 24.4 to 48.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 24.4 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/91becadf-0ab5-464f-8742-412f08bd2265) |
| 2 | pass with mocks | 92 | 0.4 | 48.8 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/58321062-f40e-4035-8fff-ff84718c0600) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Python 3.13 was required but only 3.12 was available in the container`

Attempt 2:

- 0.4 min: `requires-python >=3.13 but container has only 3.12; pip refused install without --ignore-requires-python`
- 0.1 min: `pytest-asyncio deprecation: asyncio_default_fixture_loop_scope unset`
- `RuntimeWarnings: unawaited coroutines in mock infrastructure (HAIRStore.async_save, SignalMonitor._mirror_upsert)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
