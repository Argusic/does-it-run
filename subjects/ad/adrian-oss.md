# Adrian-OSS

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/secureagentics/Adrian-OSS, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/adrian-oss

## Pinned environment

- Project commit: `c2037aa1617796d47160f54f12532aa96d5c4827`
- Test commit: `c2037aa1617796d47160f54f12532aa96d5c4827`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 8.4 to 16 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 16 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/863d638b-1738-4444-8fbd-6d00eab9f9b2) |
| 2 | pass | 100 | 3 | 8.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/7b2ce490-87bb-40a1-b16b-40db7cd0047a) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Go compiler not found in container`
- 1 min: `pip install failed (externally managed environment)`
- 2 min: `scripts/setup.py requires Docker paths (/app/migrations)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
