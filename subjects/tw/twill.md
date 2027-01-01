# twill

**Verdict: runs.** Argusic Score 70.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/area17/twill, licensed Apache-2.0, written in PHP.

Evidence and recordings: https://argusic.com/subject/twill

## Pinned environment

- Project commit: `d763dee5b60109ee38f83806e478e9c4a2ac36d5`
- Test commit: `d763dee5b60109ee38f83806e478e9c4a2ac36d5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible, run with mocked services
- Valid runs: 3; wall time 10.2 to 18 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 10 | 10.2 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/db498bf8-5cf3-43c2-afee-8fb3123cc168) |
| 2 | fail | 20 | n/a | 18 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/455c2c07-d6c9-4b60-9ff0-bf76709e44e2) |
| 3 | pass with mocks | 92 | 10 | 10.6 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/57dab3c2-c27c-4404-8229-84ba488bf0f4) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `PHP 8.x missing from container`
- `Composer missing from container`
- `MySQL not available for integration tests (DB_CONNECTION=mysql in phpunit.xml)`
- `PermissionsTest fails with SQLite: uses MySQL-only SET FOREIGN_KEY_CHECKS=0;`
- `Paratest parallel execution fails on shared SQLite file due to race conditions`

Attempt 3:

- 2 min: `PHP and Composer not pre-installed in container`
- 1 min: `MySQL not available (no mysqld, no root access)`
- 2 min: `Integration test PermissionsTest used MySQL-only SET FOREIGN_KEY_CHECKS syntax which failed on SQLite`
- 1 min: `No Chrome/Chromedriver installed; Browser (Dusk) test suite cannot run`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
