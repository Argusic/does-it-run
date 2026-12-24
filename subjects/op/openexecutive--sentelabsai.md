# OpenExecutive

**Verdict: runs with mocks.** Argusic Score 37.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/SenteLabsAI/OpenExecutive, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/run/ec2e1638-f041-4f75-9a00-ac4441bcfef9

## Pinned environment

- Project commit: `13da433bc6f3ae97e78bb8c90f06bb5e49953447`
- Test commit: `13da433bc6f3ae97e78bb8c90f06bb5e49953447`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, run with mocked services
- Valid runs: 3; wall time 0.7 to 56.1 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 0.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/ec2e1638-f041-4f75-9a00-ac4441bcfef9) |
| 2 | fail | 20 | n/a | 56.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/1a5afeb1-8674-4a04-b7e8-2fbad497da23) |
| 3 | pass with mocks | 72 | 1 | 51.3 | 1 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/97e38e89-1f8b-4ef7-b923-5b6786e54723) |

## What was observed on a clean machine

Attempt 3:

- `test_docker_dependency_layer.py::test_stale_lock_fails_the_sync fails because uv.lock does not match the project environment in this container (expected , the lock was generated on a different platform)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
