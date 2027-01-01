# corpusos

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Corpus-OS/corpusos, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/corpusos

## Pinned environment

- Project commit: `cac7f6f5b97191c1cab9143b60d26772d8e1c444`
- Test commit: `cac7f6f5b97191c1cab9143b60d26772d8e1c444`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 12.3 to 13.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 12.3 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/9f988a6c-f686-4eab-9e3f-d83ec41be59e) |
| 2 | pass with mocks | 92 | 3 | 13.7 | 6 | 6 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/1b743f3b-017d-441c-a2bc-7ae684486edd) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Per-domain conftest.py files missing , root conftest only defined MockLLMAdapter fixture used by all protocol test directories`
- 1 min: `Missing __init__.py in test subdirectories causing module collection conflicts`
- 1 min: `Framework test directories also lacking conftest.py , inherited root MockLLMAdapter`
- 2 min: `autogen-ext[chromadb] missing , 7 test errors in embedding framework adapter tests`

Attempt 2:

- 3 min: `Missing __init__.py in test directories causing import errors (No module named tests, import file mismatch)`
- 2 min: `CLI module corpus_sdk.cli:main entry point missing (file in tests/cli.py instead of corpus_sdk/cli.py)`
- 3 min: `CLI _run_suite() got multiple values for keyword argument passthrough_args`
- 1 min: `CLI passed -n auto to pytest but pytest-xdist not installed`
- 1 min: `Missing autogen_ext module for ChromaDB integration tests`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
