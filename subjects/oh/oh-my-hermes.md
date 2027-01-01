# oh-my-hermes

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/rlaope/oh-my-hermes, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/oh-my-hermes

## Pinned environment

- Project commit: `02442af9234e910c9fbf77a1c40cacb52de3259e`
- Test commit: `02442af9234e910c9fbf77a1c40cacb52de3259e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 26 to 59.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 26 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/8858cf3d-fe99-41bd-9f84-18a327410264) |
| 2 | pass with mocks | 92 | 2.5 | 59.3 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/a1ce756a-52a3-40fb-94fe-0c468ab4ba74) |
| 3 | pass | 100 | 5 | 55 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f6369295-8b7a-484b-a839-a6f1098d722e) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Test test_setup_and_install_support_localized_human_output failed: English remediation text appeared in Korean doctor output`

Attempt 2:

- `test_cli.py CliTests (350 tests) cannot run as a single class , hangs when all tests execute in one process due to resource contention in the unittest runner/temp file clean-up. Individual tests within the class all pass (verified 80+ indiv`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
