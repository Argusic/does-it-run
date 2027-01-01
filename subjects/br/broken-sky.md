# broken-sky

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/witnesstodark/broken-sky, licensed MIT, written in C++.

Evidence and recordings: https://argusic.com/subject/broken-sky

## Pinned environment

- Project commit: `6d76844bbeaf478773c5150b855a810da20c7813`
- Test commit: `6d76844bbeaf478773c5150b855a810da20c7813`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 2; wall time 7.6 to 10.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 6 | 10.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/9ee71e9b-3b94-48cd-9d7e-6e590bce13cc) |
| 2 | fail | 20 | n/a | 7.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/6b5416e6-f8fa-41fd-830c-6c039a41435e) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `PostgreSQL 18 is not available on this system (Ubuntu 24.04 repos have PG16). The accounts service requires PG18 binaries at /usr/lib/postgresql/18/bin.`
- 2 min: `The 'ss' network tool command is not installed on this container, causing 3 test errors (T9OnlyThisMachine tests).`
- 1 min: `test_identity_refused in the accounts service test suite includes a valid identity (warpig/male/cl_knight) in the list of identities that should be refused. All other identities in that list are correctly malformed, but this one passes iden`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
