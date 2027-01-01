# crucible

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/codepawl/crucible, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/crucible

## Pinned environment

- Project commit: `2f38e6176eca820e746b039e3e6241f0a0c62097`
- Test commit: `2f38e6176eca820e746b039e3e6241f0a0c62097`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 26.8 to 36.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 33 | 36.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/85b90f92-c1f7-4318-b260-a2dd407ed30b) |
| 2 | pass | 100 | 19.5 | 26.8 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/9f1c2058-4a0a-498c-9e1e-f687ffabdd31) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `System Node.js v18.19.1 is below project minimum v20.19`
- 10 min: `MCP server requires Chrome at /opt/google/chrome/chrome but none installed`
- 2 min: `bench/agent-modeling/look.mjs requires CHROME_PATH env var`

Attempt 2:

- 3.7 min: `Node.js v18.19.1 too old (needs ≥20.19)`
- 4.4 min: `MCP server not built (build/ dir missing)`
- 16.3 min: `Playwright Chromium not installed`
- 5 min: `12 MCP tests fail: Chromium not at /opt/google/chrome/chrome`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
