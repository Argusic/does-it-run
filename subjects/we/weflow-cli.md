# weflow-cli

**Verdict: runs with mocks.** Argusic Score 56 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/zhuobichen/weflow-cli, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/weflow-cli

## Pinned environment

- Project commit: `241857ca569575394e2cf8fcbc9fc24f1d75577e`
- Test commit: `241857ca569575394e2cf8fcbc9fc24f1d75577e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, run with mocked services
- Valid runs: 2; wall time 4.9 to 18.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 4.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/879fb918-75fa-4cfb-9af3-da7a6c9673e0) |
| 2 | pass with mocks | 92 | 22 | 18.6 | 5 | 5 | standard | reviewed on 2026-12-27 | [run](https://argusic.com/run/a788a861-ecbe-47be-825c-fca88a68bf1a) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `Node.js 18.19.1 below project minimum 22.13.0`
- 1 min: `No 'python' command on PATH (only 'python3')`
- 1 min: `PEP 668 externally-managed-environment blocks system pip install`
- 15 min: `Daemon test (test/daemon-ipc.test.ts) failed: export_chat_html.py sys.exit(1) on missing sqlcipher3 crashed daemon warmup handler`
- 1 min: `Python subprocess used system Node 18 for CLI tests causing ERR_REQUIRE_ESM`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
