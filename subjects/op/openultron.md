# OpenUltron

**Verdict: runs.** Argusic Score 88.8 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/codeWithNitish01/OpenUltron, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/openultron

## Pinned environment

- Project commit: `a2412a829bc1ada827d3019832ddbda320d8a094`
- Test commit: `a2412a829bc1ada827d3019832ddbda320d8a094`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 15.8 to 54.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 74.5 | 3.5 | 54.4 | 8 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/8e3b8fd9-bbe8-4223-a12d-3fe781df6431) |
| 2 | pass with mocks | 92 | 2.12 | 22.3 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/4b402f9f-e088-4078-99e3-cba2c9bbfbb9) |
| 3 | pass | 100 | 12 | 15.8 | 5 | 5 | standard | reviewed on 2026-12-29 | [run](https://argusic.com/run/9f23dab4-d4ea-4ec8-bb21-1ea392cf1d96) |

## What was observed on a clean machine

Attempt 1:

- 15 min: `IMAPConnector.sync generator not closing parent generator on close(), causing logout() to never be called`
- `tests/connectors: 5 live tests failed (need real API keys)`
- `tests/engine: 4 live tests failed (GemmaCpp engine not running)`
- `tests/security: 3 model boundary audit tests failed`
- `tests/skills: 4 live integration tests failed`
- `tests/deployment: 5 Windows ARM64 tests failed (missing unzip)`
- `Test suite hangs when running many directories together (infrastructure issue, not code)`
- `Missing edge_tts module (optional voice dependency)`

Attempt 2:

- 2.12 min: `Rust extension 'openjarvis_rust' not built (uv sync --locked does not include desktop-native group)`
- `edge_tts module missing (voice warm-up thread)`
- `13 test failures in full suite (10759 passed, 159 skipped)`

Attempt 3:

- `test_connect_no_credentials_no_crash[whatsapp_baileys] fails: npm install --production fails with node v18 (below v22 requirement for WhatsApp Baileys bridge)`
- `test_generator_close_logs_out fails: mock logout.assert_called_once() returns 0 calls`
- `5 windows_arm64_desktop tests fail: unzip command not found`
- `3 data_boundary_audit tests fail: OPENROUTER_API_KEY set in environment triggers unexpected finding`
- `edge_tts ModuleNotFoundError during voice warmup thread`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
