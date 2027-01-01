# EverOS

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/EverMind-AI/EverOS, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/everos

## Pinned environment

- Project commit: `0988e2655e72d78098353b25bec9b8a4953a739d`
- Test commit: `0988e2655e72d78098353b25bec9b8a4953a739d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 3; wall time 34.2 to 62.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 2 | 57.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/604b2f47-3c00-4063-9ca8-bf3a352ec246) |
| 2 | pass with mocks | 92 | 0.5 | 62.7 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/dd768255-4cf1-4cde-8f3f-0c9c5fb11486) |
| 3 | pass with mocks | 92 | 0.1 | 34.2 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/0a74fa28-64f5-4b89-9141-ff8b540ec952) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `NLTK data 'punkt_tab, stopwords' not installed; test_nltk.py fails`

Attempt 2:

- 1 min: `uv package manager not pre-installed`
- 1 min: `NLTK data download refused due to world-writable home directory`
- 5 min: `Server requires LLM API key to start`
- 3 min: `Embedding probe failed: mock returned wrong response format for /v1/embeddings endpoint`
- 8 min: `LLM reply failed validation against StrictOutputModel schemas (_AtomicFactsReply, _LanguageReply, etc.)`
- 2 min: `Cascade worker unrecoverable: No embedding data received`

Attempt 3:

- 0.5 min: `NLTK data download failed due to group-writable venv directory`
- 5 min: `Server refuses to start without LLM api_key configured`
- `Several test suites (test_service, test_properties, test_infra, test_benchmark_*) hang when run together`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
