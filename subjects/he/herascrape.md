# herascrape

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/herascrape/herascrape, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/herascrape

## Pinned environment

- Project commit: `34a4475f2f2ff92181ffbb0258511a6ff248c4fe`
- Test commit: `34a4475f2f2ff92181ffbb0258511a6ff248c4fe`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 2.2 to 2.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.5 | 2.4 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/aeedacd9-9495-4f51-874a-def434435d9f) |
| 2 | pass with mocks | 92 | 2 | 2.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/b58eb1f8-a6c5-4b17-b0d0-3f547d56db67) |

## What was observed on a clean machine

Attempt 1:

- 0.1 min: `ruff format found minor whitespace extra in python/docs/rate-limits.md`
- 0.1 min: `pyright reported 519 missing-import errors for httpx/pytest when run without pythonpath`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
