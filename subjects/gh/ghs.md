# ghs

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/seart-group/ghs, licensed MIT, written in Java.

Evidence and recordings: https://argusic.com/subject/ghs

## Pinned environment

- Project commit: `9f108a5799e77b990e0e1abfa9563a92ec28cc2b`
- Test commit: `9f108a5799e77b990e0e1abfa9563a92ec28cc2b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 14.1 to 15.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 13 | 15.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/e987b69e-149b-4dd0-923e-151c61bf2c3c) |
| 2 | pass | 100 | 14 | 14.1 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/f6805294-48c7-4740-95f3-b9b1a3e278af) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Java and Maven not in container`
- 7 min: `MySQL database required but not available`

Attempt 2:

- 2 min: `No Java in container`
- 1 min: `No Maven in container`
- 2 min: `MySQL 8.3 binary requires libaio.so.1, missing in container`
- 1 min: `Flyway V6 migration failed: 'STORED NOT NULL' syntax unsupported by MariaDB 11.4`
- 1 min: `Flyway V4 migration failed: 'MYSQL_ERRNO' attribute unsupported in MariaDB SIGNAL`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
