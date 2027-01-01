# code-graph-rag

**Verdict: runs.** Argusic Score 93.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/vitali87/code-graph-rag, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/code-graph-rag

## Pinned environment

- Project commit: `511d6f6aecdcb55bef1a639220eee70780bfbf4b`
- Test commit: `511d6f6aecdcb55bef1a639220eee70780bfbf4b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 54 to 117 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 86.67 | 52 | 55.5 | 3 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/d9610942-f0ae-4843-b4fe-62aa7a2940b1) |
| 2 | timeout | none | n/a | 117 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/567ad454-5a38-4907-9d99-ecd0df88e69e) |
| 3 | pass | 100 | 0.5 | 54 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/87cbd4d1-ca06-4f1d-a3b8-855b1502db1e) |

## What was observed on a clean machine

Attempt 1:

- `python3-dev not installed; tree-sitter-c/C++ grammars fail to build from source (Python.h missing)`
- 5 min: `pytest-asyncio 1.3.0 incompatible with pytest 9.x (asyncio_mode config unknown)`
- `Docker not available; Memgraph/Qdrant stack cannot start`

Attempt 3:

- 0.1 min: `pytest-asyncio config 'asyncio_mode = "auto"' in pyproject.toml [tool.pytest.ini_options] not supported by installed pytest-asyncio 1.3.0`
- 15 min: `2 tests in TestCsharpGuard failed because 'csharp_oracle_available()' could not pass the '_ensure_built' step without a real dotnet SDK , the stub dotnet didn't create the expected DLL file`
- `test_validate_coderabbit_config.py::test_the_real_schema_is_still_root_only failed , live CodeRabbit vendor schema changed; marked @pytest.mark.slow, excluded by normal '-m "not slow"' filter`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
