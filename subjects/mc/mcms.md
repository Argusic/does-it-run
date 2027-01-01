# MCMS

**Verdict: runs with mocks.** Argusic Score 86 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ming-soft/MCMS, licensed MIT, written in Java.

Evidence and recordings: https://argusic.com/subject/mcms

## Pinned environment

- Project commit: `22c575b4d8df80dbca64b485174b68533c2f0ca2`
- Test commit: `22c575b4d8df80dbca64b485174b68533c2f0ca2`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 2; wall time 18.9 to 23.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 24 | 23.7 | 4 | 4 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/c6c328bd-5759-439e-aa50-f7528b578be5) |
| 2 | fail | 80 | 20 | 18.9 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/053adbb8-3494-4e85-8977-8cd0b9326ab2) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `No JDK 17 installed in environment`
- 2 min: `No Maven installed in environment`
- 15 min: `No MySQL database available (MySQL is a hard requirement of the project)`
- 1 min: `Missing ehcache.xml referenced in application.yml`

Attempt 2:

- 2 min: `JDK 17 not installed in environment`
- 1 min: `Maven not installed in environment`
- 10 min: `MySQL 8.0+ not installed in environment`
- 3 min: `Missing libaio.so.1 shared library required by mysqld`
- 2 min: `MySQL lower_case_table_names=0 caused table name case mismatch`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
