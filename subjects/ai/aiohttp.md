# aiohttp

**Verdict: runs.** Argusic Score 97.8 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/aio-libs/aiohttp, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/aiohttp

## Pinned environment

- Project commit: `60bffb410dcdd46ec96d843854edec44e8c05557`
- Test commit: `60bffb410dcdd46ec96d843854edec44e8c05557`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 6.7 to 14 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 14 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/53427ea4-8d8e-4775-9b61-b00a216af5f3) |
| 2 | pass | 100 | 5 | 6.7 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/0b1515d3-55f0-437d-aa83-28e9de2c1960) |
| 3 | pass | 93.33 | 3 | 11.3 | 9 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/db88ecb5-2a98-4c39-b165-38586851ca14) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `externally-managed-environment blocks system pip install`
- 0.5 min: `git submodules not initialized`
- 1 min: `Cython .c files missing (mask, reader_c, _http_writer, _find_header)`
- 1 min: `pytest_cov and pytest_aiohttp plugins not found`
- 0.5 min: `ModuleNotFoundError for Brotli and gunicorn in test suite`
- 2 min: `test_body_part_reader_payload_write fails: mock.create_autospec(write=write, spec_set=True) ignores the write kwarg in Python 3.12`

Attempt 2:

- 3 min: `Python.h not found (python3-dev not installed) , C extensions could not compile`
- 1 min: `test_no_warnings[aiohttp.worker] , missing optional dependency gunicorn`
- 1 min: `test_feed_eof_no_err_brotli , Brotli library not installed`
- 1 min: `test_run_app_preexisting_inet6_socket and test_test_server_hostnames[::1-::1] , IPv6 not available in container`
- 1 min: `test_body_part_reader_payload_write , multipart mock test assertion error`

Attempt 3:

- 1 min: `git submodule not initialized`
- 1 min: `externally-managed-environment (PEP 668)`
- 1 min: `C extension .c files not generated (missing cython)`
- `python3-dev not installed (C extensions cannot compile)`
- 1 min: `ModuleNotFoundError: gunicorn`
- 1 min: `ModuleNotFoundError: Brotli`
- 1 min: `Missing test dependencies (pytest-aiohttp, pytest-mock, freezegun, coverage)`
- `IPv6 not available in container , test_test_server_hostnames[::1-::1] fails`
- `test_body_part_reader_payload_write fails (deflate decompress bug in pure Python mode)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
