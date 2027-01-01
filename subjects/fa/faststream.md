# faststream

**Verdict: runs.** Argusic Score 88 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ag2ai/faststream, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/faststream

## Pinned environment

- Project commit: `31df8dac071bb47d05537afdf8fa50b36eda6354`
- Test commit: `31df8dac071bb47d05537afdf8fa50b36eda6354`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 34.4 to 50.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 80 | 0.22 | 41.9 | 1 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/6ae9f1ff-87f9-4110-86bf-1a3a4fd03f1f) |
| 2 | pass with mocks | 92 | 2.5 | 50.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/c3a6a7f9-c24d-4c74-bd2f-79e026db52e4) |
| 3 | pass with mocks | 92 | 2 | 34.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/85da9b78-b214-4d2c-b120-28d147f57580) |

## What was observed on a clean machine

Attempt 1:

- `test_serve_asyncapi_docs_from_app_with_reload fails on first run due to missing @pytest.mark.slow() marker and --reload file-watcher startup timing`

Attempt 2:

- `NATS KV path test hangs with no NATS server available`

Attempt 3:

- 15 min: `test_nats_kv_path in tests/utils/context/test_path.py hangs because it is marked connected (needs real NATS) but not slow, so running pytest with default -m 'not slow' filter doesn't skip it and it blocks forever connecting to NATS`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
