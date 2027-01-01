# iot-inspector-client

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/nyu-mlab/iot-inspector-client, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/iot-inspector-client

## Pinned environment

- Project commit: `cae56e6e890f7839edd84e382f72cadbb5add2ef`
- Test commit: `cae56e6e890f7839edd84e382f72cadbb5add2ef`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 2.4 to 10 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 28 | 10 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/237dc67e-0ed0-45ae-8896-9e132949655a) |
| 2 | pass | 100 | 1 | 2.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/acaf6cde-6bb6-4f5b-961e-13031bc591dd) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `pytest not declared in pyproject.toml/uv.lock`
- 2 min: `iot_inspector console script fails: ModuleNotFoundError No module named 'page_manager'`
- 10 min: `packet_collector exits unless MongoDB is reachable (no mongod in container)`

Attempt 2:

- `libpcap-dev system package not installed (no root)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
