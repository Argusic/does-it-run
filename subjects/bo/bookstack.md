# BookStack

**Verdict: runs with mocks.** Argusic Score 68 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/BookStackApp/BookStack, licensed MIT, written in PHP.

Evidence and recordings: https://argusic.com/subject/bookstack

## Pinned environment

- Project commit: `1633b3ab281b2df34a1c03e9370a2b756ba4d894`
- Test commit: `1633b3ab281b2df34a1c03e9370a2b756ba4d894`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 3; wall time 2.9 to 32.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 31 | 32.8 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/ccefd565-d911-4326-8a0c-faa5f62f384b) |
| 2 | fail | 20 | n/a | 2.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/b644aa44-65b4-4ea2-825d-6391b944d993) |
| 3 | pass with mocks | 92 | 20 | 19.5 | 17 | 17 | standard | not yet reviewed | [run](https://argusic.com/run/9b26a732-f996-4268-bfbc-ed978e3f31bf) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `PHP and Composer not installed`
- 3 min: `No MySQL database server available`
- 1 min: `Migration macro 'indexed()' undefined in Laravel 12`
- 1 min: `LDAP tests fail (7 errors, 22 failures) - PHP ext-ldap not loaded`
- 1 min: `PDF export test failure - php not in PATH for subprocess`
- 1 min: `Config tests fail - STORAGE_TYPE=local_secure not supported and MySQL port mismatch 3307 vs 3306`

Attempt 3:

- 2 min: `PHP not installed in container`
- 3 min: `No database server available (MySQL required)`
- 1 min: `Migration 2016_01_11: Cannot add NOT NULL column to existing table (SQLite)`
- 2 min: `Migration 2016_04_20: Cannot add NOT NULL columns to roles table (SQLite)`
- 2 min: `Migration 2016_09_29: Cannot drop column with index / duplicate column (SQLite)`
- 1 min: `Migration 2017_04_20: Cannot add NOT NULL columns / MySQL-style UPDATE syntax (SQLite)`
- 1 min: `Migration 2020_08_04: Cannot drop primary key column (SQLite)`
- 1 min: `Migration 2020_08_04 (name): Cannot drop column with index (SQLite)`
- 1 min: `Migration 2020_11_07: Column rename fails / index blocks column drop (SQLite)`
- 1 min: `Migration 2021_03_08: Cannot add NOT NULL column (SQLite)`
- 1 min: `Multiple migrations: Cannot add NOT NULL boolean columns (SQLite)`
- 1 min: `Migration 2022_07_16: Index blocks column drop (SQLite)`
- 1 min: `Migration 2022_10_08: Index blocks column drop on 4 tables (SQLite)`
- 2 min: `Migration 2023_01_24: Stale index blocks column drop (SQLite)`
- 1 min: `Migration 2025_09_15: Composite PK with autoincrement not supported (SQLite)`
- 1 min: `Migration 2026_07_27: utf8mb4_bin collation not supported (SQLite)`
- `1123 test errors and 96 failures due to SQLite case-sensitive string comparison vs MySQL case-insensitive collation`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
