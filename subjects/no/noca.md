# NOCA

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/NVIDIA/NOCA, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/noca

## Pinned environment

- Project commit: `72b437056c411ef82189919955a30ce6ed541798`
- Test commit: `72b437056c411ef82189919955a30ce6ed541798`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 7.9 to 19.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 4 | 7.9 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/dcebe4f4-9566-49cc-a686-cb0ba52e3bca) |
| 2 | pass | 100 | 2 | 19.6 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/0eef6313-7151-4af2-b258-cb810eb2b48e) |
| 3 | pass | 100 | 2.1 | 11.2 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/2f082bd9-0ac2-4fb6-80ca-98e64d94d1ec) |

## What was observed on a clean machine

Attempt 2:

- 0.5 min: `Go toolchain not available in container`
- 0.5 min: `uv not available for agent dependency management`

Attempt 3:

- 0.5 min: `Missing tests/__init__.py and tests/fixtures/__init__.py caused ModuleNotFoundError for 'tests' package`
- 0.1 min: `Tests use relative sibling imports (e.g., 'from test_config import VALID') that require tests/ on PYTHONPATH`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
