# newspaper

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/codelucas/newspaper, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/newspaper

## Pinned environment

- Project commit: `f8e3cb63c87ff53080fab77f4bafef2ecf8179f7`
- Test commit: `f8e3cb63c87ff53080fab77f4bafef2ecf8179f7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 2.9 to 4.4 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1.5 | 4.4 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/991ba54c-f9ff-42e2-99e9-6b322bdf96ba) |
| 2 | pass with mocks | 92 | 2 | 2.9 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/0bd25ea2-7cad-45e8-8256-b660d77f6cf3) |

## What was observed on a clean machine

Attempt 1:

- 0.3 min: `lxml.html.clean module split into separate lxml_html_clean package`
- 0.2 min: `NLTK punkt_tab resource missing (NLTK 3.10+ renamed punkt to punkt_tab)`
- 0.3 min: `Chinese expected text file (tests/data/text/chinese.txt) contained overlong-encoded C2 93 / C2 94 bytes instead of proper UTF-8 curly quotes`

Attempt 2:

- 1 min: `Externally-managed Python environment blocks pip install system-wide`
- `ModuleNotFoundError: No module named setuptools`
- `ImportError: lxml.html.clean module is now separate project lxml_html_clean`
- `NLTK LookupError: Resource punkt_tab not found`
- 1 min: `Chinese fulltext test failure: double-encoded UTF-8 curly quotes in tests/data/text/chinese.txt`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
