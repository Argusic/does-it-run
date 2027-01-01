# OpenPlexity-Pages

**Verdict: runs with mocks.** Argusic Score 56 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/alexfazio/OpenPlexity-Pages, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/openplexity-pages

## Pinned environment

- Project commit: `e642f658240f720052f3cac6c5a998711fc36372`
- Test commit: `e642f658240f720052f3cac6c5a998711fc36372`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 2; wall time 5.7 to 14.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 25 | 14.8 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/591c4bfc-df5b-423e-b58c-f70e757151f0) |
| 2 | fail | 20 | n/a | 5.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/2ddc9f3f-e66e-4301-b51b-f173f06c8eb0) |

## What was observed on a clean machine

Attempt 1:

- 8 min: `chroma-hnswlib==0.7.3 removed from PyPI; source build fails without python3-dev (C extension can't compile)`
- 15 min: `crewai>=0.75 dropped embedchain dependency but changed Agent API; old Agent(..., llm=ChatGroq(...)) hangs on network I/O at constructor in new crewai`
- 1 min: `serper_api.py required live SERPER_API_KEY to make HTTP requests`
- 1 min: `groq_search.py required live keys and made real API calls`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
