# corpusos

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Corpus-OS/corpusos, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/corpusos

## Pinned environment

- Project commit: `cac7f6f5b97191c1cab9143b60d26772d8e1c444`
- Test commit: `cac7f6f5b97191c1cab9143b60d26772d8e1c444`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 12.3 to 12.3 minutes
- Methodology: version 1.4, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Run page |
|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 12.3 | 4 | 4 | [run](https://argusic.com/run/9f988a6c-f686-4eab-9e3f-d83ec41be59e) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Per-domain conftest.py files missing , root conftest only defined MockLLMAdapter fixture used by all protocol test directories`
- 1 min: `Missing __init__.py in test subdirectories causing module collection conflicts`
- 1 min: `Framework test directories also lacking conftest.py , inherited root MockLLMAdapter`
- 2 min: `autogen-ext[chromadb] missing , 7 test errors in embedding framework adapter tests`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
