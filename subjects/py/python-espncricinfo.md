# python-espncricinfo

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/outside-edge/python-espncricinfo, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/python-espncricinfo

## Pinned environment

- Project commit: `c556c9a209fb40fb2a1d68a90ed95ad04b592cdd`
- Test commit: `c556c9a209fb40fb2a1d68a90ed95ad04b592cdd`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 1.2 to 4.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 2.5 | 1.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/27d745a6-5894-48e8-905c-55638dbc59a5) |
| 2 | pass | 100 | 1 | 4.7 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/5d71b4fc-51f9-4028-8007-5172ad8681f2) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `pip install failed on system Python due to externally-managed-environment (PEP 668)`
- `pytest module not found after install`
- 22 min: `Playwright WebKit cannot launch , missing 13 system shared libraries (libgstreamer-1.0.so.0, libxslt.so.1, etc.) and no root access to install them`
- 10 min: `Integration tests fail because ESPN Cricinfo Akamai CDN returns 403 for headless browser requests from this container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
