# curl_cffi

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/lexiforest/curl_cffi, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/curl-cffi

## Pinned environment

- Project commit: `ba87df75970b983e47a80257b89e59e36b0f0d08`
- Test commit: `ba87df75970b983e47a80257b89e59e36b0f0d08`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 6.6 to 38.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 38.1 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/bcf43944-77dd-4a5d-a398-e0e4d8cd6bd8) |
| 2 | pass | 100 | 1.2 | 6.6 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/70b9ca4a-4c89-4937-b392-fd383f744013) |
| 3 | pass | 100 | 12 | 9.3 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/62b1ae73-1e9f-4645-a2ad-5c7042e1573a) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Source build failed: missing python3.12-dev headers (pyconfig.h) - cannot install system packages without root`
- 3 min: `test_sync_websockets.py failed at collection: WebSocket._MAX_CURL_FRAME_SIZE attribute mismatch between installed wheel and source tree`
- 5 min: `Background /tmp/or-proxy.py process occupied ports needed by test fixtures, causing hangs`
- 10 min: `Several stress/performance tests hang due to resource constraints in container (test_high_parallel, test_high_concurrency, test_huge_payload, test_high_frequency_ping_pong, test_multithreaded_event_loops)`

Attempt 2:

- 1.5 min: `Cannot build from source: pyconfig.h missing (python3-dev not installed, no root)`

Attempt 3:

- 1 min: `externally-managed-environment blocks system pip install`
- 2 min: `python3-dev not installed (no root), pyconfig.h missing, cannot build _wrapper from source`
- 1 min: `lib.curl_multi_setopt missing in _wrapper.abi3.so from pip 0.17.1 (named _curl_multi_setopt instead)`
- 2 min: `test dependencies not installed`
- 1 min: `threads tests fail due to missing eventlet/gevent and gevent monkey-patch issues`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
