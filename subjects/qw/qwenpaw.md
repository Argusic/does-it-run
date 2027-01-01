# QwenPaw

**Verdict: runs.** Argusic Score 70.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/agentscope-ai/QwenPaw, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/qwenpaw

## Pinned environment

- Project commit: `ce748971ea9c20e714cfc1ae1a13d82a535e1cda`
- Test commit: `ce748971ea9c20e714cfc1ae1a13d82a535e1cda`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible, run with mocked services
- Valid runs: 3; wall time 41.1 to 44.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 25 | 44.3 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/ea39da56-b35d-4e1d-9b2f-d287db541ab9) |
| 2 | fail | 20 | n/a | 42.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/68c39526-04a1-4571-bb33-8b2b66c5bff3) |
| 3 | pass with mocks | 92 | 2 | 41.1 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/9bdc9aaf-5154-4142-9728-8b000735f11d) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `'qwenpaw init --defaults' without --accept-security aborted because security confirmation requires interactive TTY`
- 3 min: `Frontend build (npm run build) hit Node.js OOM with default heap`
- 1 min: `pip install failed due to externally managed environment (PEP 668)`
- 1 min: `test_remote_download assertion failed: expected file mode 0o644 but umask 0002 produces 0o664`

Attempt 3:

- 1 min: `Module collision: tests/unit/routers/test_backup.py and tests/integration/test_backup.py share the same basename, causing pytest ImportError`
- 1 min: `Fixture sdk_dependency_fixture.py: FileNotFoundError when iterating site.getsitepackages() directories that don't exist in the venv`
- 1 min: `Integration tests fail: 97 collection errors due to missing 'helpers' module (tests/integration/ is a package with __init__.py, but test files use bare 'from helpers import ...')`
- `Integration tests: browser tests fail because Playwright browsers are not installed in the container`
- `Integration tests: many tests require external services (DingTalk, Feishu, QQ, WeChat, etc.) and fail without them`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
