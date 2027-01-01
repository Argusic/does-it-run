# HouseMaxer

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/MaxeThis/HouseMaxer, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/housemaxer

## Pinned environment

- Project commit: `5bb1e5e8627c3ea287f1fabb409889793fc20eb1`
- Test commit: `5bb1e5e8627c3ea287f1fabb409889793fc20eb1`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 1.6 to 44.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 12 | 1.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/9d056293-108b-4998-ad1b-800f84c9bb73) |
| 2 | pass | 100 | 44 | 44.4 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/c180304f-51a1-439d-b922-114a7eeea32c) |

## What was observed on a clean machine

Attempt 2:

- 5 min: `pycares 5.x incompatible with aiodns 3.2.0 (HA requirement) - TypeError in DNS resolver`
- 10 min: `pyspeex-noise==1.0.2 cannot build from source - missing python3-dev (Python.h)`
- 8 min: `HA startup hung after version warning due to dependency version mismatches from ESPHome installation in same venv`
- 3 min: `frontend imports fail when --skip-pip used because hassil and other deps aren't pre-installed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
