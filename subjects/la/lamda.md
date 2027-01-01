# lamda

**Verdict: runs with mocks.** Argusic Score 68 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/firerpa/lamda, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/lamda

## Pinned environment

- Project commit: `fd675997269fc9e6e9e5c52aee6a35db065ce7b6`
- Test commit: `fd675997269fc9e6e9e5c52aee6a35db065ce7b6`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 3; wall time 3.7 to 6.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 5.2 | 6.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/4248b81b-6f1e-4cce-8508-b432c0873a27) |
| 2 | fail | 20 | n/a | 4.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/d1e937bf-f2f8-4b3b-a09d-e4bcd81c6ea6) |
| 3 | pass with mocks | 92 | 1.5 | 3.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/ef03e6d1-539a-4679-bd3f-8cee56609a85) |

## What was observed on a clean machine

Attempt 1:

- 2.1 min: `System Python 3 is externally managed (PEP 668), preventing direct pip install`

Attempt 3:

- 3 min: `tools/cert.py uses deprecated datetime.datetime.utcnow() (Python 3.12+)`
- 2 min: `root.crt had non-positive serial number triggering cryptography deprecation warning`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
