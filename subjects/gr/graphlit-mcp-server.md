# graphlit-mcp-server

**Verdict: runs with mocks.** Argusic Score 86 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/graphlit/graphlit-mcp-server, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/graphlit-mcp-server

## Pinned environment

- Project commit: `1b94b887ba1692f7226ebc306b9ab7a02ce8b0f4`
- Test commit: `1b94b887ba1692f7226ebc306b9ab7a02ce8b0f4`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 2; wall time 5.1 to 10 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 2 | 10 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/6283f7c7-ff52-49a2-b618-8e4ecb0df167) |
| 2 | fail | 80 | 0.7 | 5.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/df4fd36e-9d5f-4fba-b116-cf1c441e1b53) |

## What was observed on a clean machine

Attempt 2:

- 0.3 min: `zod-to-json-schema transitive dependency not installed on first npm install, causing ERR_MODULE_NOT_FOUND at runtime`
- `smithery.yaml references build/index.js but files compile to dist/index.js`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
