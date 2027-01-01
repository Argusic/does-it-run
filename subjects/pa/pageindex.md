# PageIndex

**Verdict: runs.** Argusic Score 90.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/VectifyAI/PageIndex, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/pageindex

## Pinned environment

- Project commit: `037a7dbacfb9a19f38b354ce60cee5094b3f854c`
- Test commit: `037a7dbacfb9a19f38b354ce60cee5094b3f854c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible, run with mocked services
- Valid runs: 3; wall time 3.1 to 10.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2.25 | 3.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/dba063e0-76b1-4b5f-8353-7556957110b4) |
| 2 | fail | 80 | 0.27 | 3.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/2c6b66d0-cbfb-4233-a5c9-89e069e0f330) |
| 3 | pass with mocks | 92 | 0.8 | 10.2 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/355d8d0a-fa4a-48f4-b43b-288324108579) |

## What was observed on a clean machine

Attempt 3:

- `/usr/bin/time not installed`
- `rm -f command rejected by tool wrapper`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
