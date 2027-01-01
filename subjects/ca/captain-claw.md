# captain-claw

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/kstevica/captain-claw, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/captain-claw

## Pinned environment

- Project commit: `112dd7635ab2acc4963fa103a1b634e98396702d`
- Test commit: `112dd7635ab2acc4963fa103a1b634e98396702d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 2; wall time 7.1 to 44 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 44.2 | 44 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/897a9e58-e0a7-4ea1-84de-3d2a7b4efc5e) |
| 2 | fail | 20 | n/a | 7.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/4bd1e43f-05bd-435d-8411-216fc8803858) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `test_turn_deliverables.py::test_the_turn_start_comes_from_the_session_when_not_given fails with timestamp precision race when the message ISO timestamp rounds to a float slightly above the file's mtime`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
