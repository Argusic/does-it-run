# usql

**Verdict: runs.** Argusic Score 70 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/xo/usql, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/usql

## Pinned environment

- Project commit: `687d7b5deaa19ed36adffc9158e8e85fa7828a1b`
- Test commit: `687d7b5deaa19ed36adffc9158e8e85fa7828a1b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 10.2 to 16.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 90 | 10 | 13.2 | 4 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/613bb600-effa-470f-b1bc-ec71e4e1204f) |
| 2 | fail | 20 | n/a | 16.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/a4f1b453-6404-4438-a29f-289cd24b30d1) |
| 3 | pass | 100 | 9 | 10.2 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/90d4dedb-af79-4453-abc3-ca9e9650d7aa) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go compiler not found in container`
- 1 min: `Test recording expects PAGER='less' but container has PAGER='more'`
- `Docker-dependent tests (informationschema, postgres, sqlserver) fail - no Docker socket available`
- `ODBC driver build fails - missing unixODBC development headers`

Attempt 3:

- `build.sh fails because the 'file' command is not installed (non-fatal , only used to display binary type after the build succeeds)`
- `go test with -tags all fails because odbc driver needs unixODBC headers (sql.h)`
- `4 test packages require Docker (drivers, drivers/clickhouse, drivers/metadata/informationschema, drivers/metadata/postgres, drivers/sqlserver)`
- 1 min: `CLI test failed on first run because the golden file expected 'less' but container has 'more' as PAGER`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
