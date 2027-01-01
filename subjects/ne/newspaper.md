# newspaper

**Verdict: runs.** Argusic Score 94.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/codelucas/newspaper, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/newspaper

## Pinned environment

- Project commit: `f8e3cb63c87ff53080fab77f4bafef2ecf8179f7`
- Test commit: `f8e3cb63c87ff53080fab77f4bafef2ecf8179f7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 2.9 to 4.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1.5 | 4.4 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/991ba54c-f9ff-42e2-99e9-6b322bdf96ba) |
| 2 | pass with mocks | 92 | 2 | 2.9 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/0bd25ea2-7cad-45e8-8256-b660d77f6cf3) |
| 3 | pass with mocks | 92 | 1 | 3 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/cb5d9a89-1cb4-4308-9167-357b182b90e1) |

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

Attempt 3:

- 1 min: `Externally-managed Python environment prevents system-wide pip install`
- 0.5 min: `setup.py failed: no module named setuptools`
- 0.5 min: `ImportError: lxml.html.clean module is now a separate project lxml_html_clean`
- 0.5 min: `NLTK punkt_tab resource not found (nltk was updated and changed its tokenizer data paths)`
- 2 min: `test_chinese_fulltext_extract assertion failed , test data file had raw \x93/\x94 bytes (Windows-1252 control chars) instead of UTF-8 encoded U+201C/U+201D curly quotes`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
