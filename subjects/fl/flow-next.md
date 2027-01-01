# flow-next

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/gmickel/flow-next, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/flow-next

## Pinned environment

- Project commit: `93164259028c92f2a06342bca8955a8232f8e870`
- Test commit: `93164259028c92f2a06342bca8955a8232f8e870`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 26.6 to 49.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0 | 49.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/962ccb3a-cb90-41ac-8428-99c63e7ec022) |
| 2 | pass | 100 | 12 | 26.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/6d32136c-7da0-487e-86af-940c44347cc9) |

## What was observed on a clean machine

Attempt 1:

- 8 min: `Ruff F402 lint warnings: 3 variable-shadowing instances in plugins/flow-next/scripts/flowctl.py where loop variable 'field' shadows dataclass import 'field' from line 35`
- 3 min: `Bug from initial fix: one 'if field in walkthrough:' was missed in the rename, so openItems validation would never run (checked 'field' dataclass import instead of 'fname' loop variable)`
- 5 min: `test_chain_consumer_fixtures.py timeout: 35 tests all pass but take ~171s to run (creates real git repos with stubbed gh); parallel runner's 180s limit was barely exceeded`

Attempt 2:

- 1 min: `test_chain_consumer_fixtures.py timed out (120s default) in parallel runner , needs 162s`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
