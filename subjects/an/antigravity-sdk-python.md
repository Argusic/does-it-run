# antigravity-sdk-python

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/google-antigravity/antigravity-sdk-python, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/antigravity-sdk-python

## Pinned environment

- Project commit: `12f9a4c3becf487302dc799b0f59054f01f3ddb9`
- Test commit: `12f9a4c3becf487302dc799b0f59054f01f3ddb9`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 5.6 to 11.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 15 | 11.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/0839d130-e024-4250-a7cf-e14d23e42c56) |
| 2 | pass with mocks | 92 | 14 | 6.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/15b6f9c3-c4b5-4c49-831d-f72e23f8493e) |
| 3 | pass | 100 | 5 | 5.6 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/46a33068-7891-40e2-9077-b780d3868c3b) |

## What was observed on a clean machine

Attempt 1:

- 10 min: `Failed tests: 10 tests crashed with RuntimeError: Could not find default localharness binary in clean checkout where binary is absent`

Attempt 2:

- 3 min: `Missing protobuf compiled modules (*_pb2.py) in google/antigravity/proto/`
- 4 min: `Test RuntimeError: Could not find default localharness binary in several test classes`

Attempt 3:

- 1 min: `Proto files not compiled , missing google/antigravity/proto/*_pb2.py. ImportError: cannot import name 'localharness_pb2'`
- 1 min: `localharness binary not found , _get_default_binary_path() raises RuntimeError for several tests constructing LocalConnectionStrategy`
- `3 end-to-end tests fail because they require the real localharness Go binary to run the full harness protocol (stdin/stdout handshake + WebSocket). The real binary is only distributed in the PyPI wheel.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
