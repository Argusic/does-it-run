# laravel-backup

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/spatie/laravel-backup, licensed MIT, written in PHP.

Evidence and recordings: https://argusic.com/subject/laravel-backup

## Pinned environment

- Project commit: `2b39b6b0fb98eefb95f1ef6b6311983396823c72`
- Test commit: `2b39b6b0fb98eefb95f1ef6b6311983396823c72`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 5.9 to 40.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 13.8 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/a799fd99-0ebb-4a57-b578-c5971c9a7425) |
| 2 | pass | 100 | 38 | 40.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/03e25cef-2a9c-4c69-b58e-846d240c4a95) |
| 3 | pass | 100 | 4.5 | 5.9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/2b2b85a9-8e1a-4fcc-9de2-360b3bc92454) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `PHP binary not found in container (no php, no composer, no apt)`
- 2 min: `sqlite3 CLI not found, causing all --only-db backup tests to fail (21 failures)`

Attempt 2:

- 6 min: `php not installed in container; composer not installed`
- 15 min: `mysqldump not found: default test DB connection is MySQL and the binary is unavailable without root`
- 25 min: `FileSelection wildcard exclusion failed because this static PHP build lacks the GLOB_BRACE constant`

Attempt 3:

- 2 min: `PHP, Composer, and sqlite3 CLI not installed in container`
- 2.5 min: `169 tests: 22 failed due to missing sqlite3 CLI binary (db-backed tests could not run) and 1 failed due to missing GLOB_BRACE constant in PHP (FileSelection wildcard exclusion didn't match dotfiles)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
