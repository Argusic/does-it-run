# OpenAver

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/slive777/OpenAver, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/openaver

## Pinned environment

- Project commit: `b2f868c5f3530f2b0caa446c216a8f96d8f6d288`
- Test commit: `b2f868c5f3530f2b0caa446c216a8f96d8f6d288`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 11.7 to 21.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 11.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/9bc06fa1-62e6-4282-b949-58cc3b5bdaac) |
| 2 | pass with mocks | 92 | 1.5 | 21.9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/7609d489-fbf5-4e2f-af6b-1d30424ab909) |

## What was observed on a clean machine

Attempt 2:

- `core/gallery_generator.py:205: SyntaxWarning invalid escape sequence`
- `test_actress_canary.py: minnano-av returns 403 (external site blocked in container)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
