# QuantDinger

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/OpenByteInc/QuantDinger, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/quantdinger

## Pinned environment

- Project commit: `a9c722e024760c490e9f348fd0cca333b170b8c8`
- Test commit: `a9c722e024760c490e9f348fd0cca333b170b8c8`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 4.7 to 7.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 6.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/cb8a1928-6f90-427d-a8ea-7d6f5996dedd) |
| 2 | pass with mocks | 92 | 2 | 4.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/a919bef4-ebb3-42fd-a172-55f651e2d4c0) |
| 3 | pass | 100 | 7 | 7.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/665a928d-1fc9-43f2-90ec-2dfb4369823c) |

## What was observed on a clean machine

Attempt 3:

- 4 min: `No PostgreSQL installed in container; downloaded and extracted Ubuntu postgresql-16 deb packages (server, client, libpq5) to /tmp/pg_ubuntu/ and ran initdb/start manually`
- `One test failure: test_bitget_reality_public_candles_use_native_symbol_and_v3 asserts endpoint ends with '/api/v3/market/candles' but the codebase uses '/api/v3/market/history-candles' , pre-existing test bug`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
