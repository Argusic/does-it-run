# qor

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/qor/qor, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/qor

## Pinned environment

- Project commit: `79e51bd0739a481b01546642db390f070dae57f3`
- Test commit: `79e51bd0739a481b01546642db390f070dae57f3`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 4 to 39.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 39 | 39.6 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/5186554d-feb7-4f70-a2fa-4e88473c9a1c) |
| 2 | pass | 100 | 5 | 5.8 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/1b52efdc-12fd-4a43-ab04-13e03856b7f5) |
| 3 | pass with mocks | 92 | 3 | 4 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/1a1c7ce2-481b-4e6e-8ead-5835316f0160) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Go compiler not found in container`
- 23 min: `No database server available for tests`
- 1 min: `Gulp frontend build fails because admin views are in a separate sibling repo`

Attempt 2:

- 2 min: `No Go compiler was pre-installed (required go >= 1.26, only apt go1.22 available)`
- 2 min: `No PostgreSQL server was available for tests`

Attempt 3:

- 0.5 min: `Go compiler not found in container`
- 1.5 min: `No PostgreSQL/MySQL available for tests; test_db.go hardcoded to postgres/mysql`
- 1 min: `6 resource tests fail on SQLite due to publish2.Version composite primary key pattern`
- `Frontend gulp build fails: admin module assets not checked out`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
