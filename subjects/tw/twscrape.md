# twscrape

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/vladkens/twscrape, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/twscrape

## Pinned environment

- Project commit: `c1500f26c1b35c7225f40309e9b4f67c1c28d297`
- Test commit: `c1500f26c1b35c7225f40309e9b4f67c1c28d297`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 3; wall time 1 to 2.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 1 | 1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/0c756b39-23d6-44c8-bf9e-8ac02e92e9e9) |
| 2 | pass with mocks | 92 | 2 | 2.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/179e3fdc-27cb-40c3-af95-a5604f1b9448) |
| 3 | pass with mocks | 92 | 0.2 | 1.3 | 0 | 0 | standard | reviewed on 2027-01-01 | [run](https://argusic.com/run/45fc356c-f477-4b6c-bf97-9acf448cd9bb) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `pytest collection failed: tests/test_http.py imports curl_cffi, ModuleNotFoundError`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
