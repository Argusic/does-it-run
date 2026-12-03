# vibe-seller

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/zpoint/vibe-seller, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/vibe-seller

## Pinned environment

- Project commit: `5d2f58f552d3f35b66e76248e1fc6895447fd413`
- Test commit: `5d2f58f552d3f35b66e76248e1fc6895447fd413`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 60.5 to 60.5 minutes
- Methodology: version 1.4, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Run page |
|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 28 | 60.5 | 6 | 6 | [run](https://argusic.com/run/69fc7eab-22cb-470c-8157-9688e09c2f67) |

## What was observed on a clean machine

Attempt 1:

- 8 min: `Node.js 18.19.1 does not meet frontend dependency requirement (Vite needs 20.19+). The 'pnpm build' step failed at first.`
- 3 min: `The @tailwindcss/oxide-linux-x64-gnu native binding was not installed because pnpm skipped optional deps when first run under Node.js 18.`
- 5 min: `pytest-asyncio 1.5.0 (old version installed by default) does not support the 'asyncio_default_fixture_loop_scope' ini option, and with 'filterwarnings=error' in pytest.ini, the unknown-option PytestConfigWarning became an error during colle`
- 2 min: `uv binary not on system PATH, causing 'test_posix_hands_over_the_real_upgrade_command' to fail.`
- `test_cdp_client_collision.py fixture teardown RuntimeError (Event loop is closed) , a test harness issue where an asyncio task is cancelled after the loop closes.`
- `test_scoped_stops_server_and_its_children_only failed because a spawned uvicorn subprocess survived longer than the test's poll timeout. Timing issue in CI-like container environment.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
