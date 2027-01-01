# agent-traffic-analytics

**Verdict: runs.** Argusic Score 96.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/tartini-ai/agent-traffic-analytics, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/agent-traffic-analytics

## Pinned environment

- Project commit: `313fe5363a14897784586e9d440978845acc6a09`
- Test commit: `313fe5363a14897784586e9d440978845acc6a09`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 8.2 to 21 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 8.2 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/c69737b0-f348-4572-be0a-b03e9f6229fb) |
| 2 | pass | 93.33 | 20 | 21 | 3 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/b2a3eb84-e544-4845-9a84-89ea5745b919) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js v18.19.1 too old for web UI build (needs >=22.22.0)`
- 1 min: `web/dist/ not built initially; server returned 503 on local page`
- 1 min: `test_edge_vectors.CrossLanguage test failed: system node v18 lacks crypto global`

Attempt 2:

- 3 min: `System Node.js v18.19.1 too old for web frontend build (requires >=22.22.0)`
- 2 min: `test_edge_vectors.py CrossLanguage test failed: system node v18 lacks global Web Crypto API (crypto.subtle)`
- 2 min: `Web frontend Playwright tests (home.test.mjs, dashboard.test.mjs, etc.) cannot run: no Chromium browser installed and cannot install system packages (no root)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
