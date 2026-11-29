# google-searchconsole

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/joshcarty/google-searchconsole, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/google-searchconsole

## Pinned environment

- Project commit: `9ab5a2651c3eb06d862d4b604babd84cbb7b48c0`
- Test commit: `9ab5a2651c3eb06d862d4b604babd84cbb7b48c0`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 1; wall time 7.3 to 7.3 minutes
- Methodology: version 1.4, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Run page |
|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 1 | 7.3 | 3 | 3 | [run](https://argusic.com/run/d343e747-92e9-407a-96cf-f0284d1b2346) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Externally-managed Python environment blocked system-wide pip install`
- 1 min: `ModuleNotFoundError: No module named 'dotenv'`
- 2 min: `Mock returned position field for googleNews search type causing TypeError in test`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
