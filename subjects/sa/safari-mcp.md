# safari-mcp

**Verdict: runs with mocks.** Argusic Score 51 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/achiya-automation/safari-mcp, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/safari-mcp

## Pinned environment

- Project commit: `0c7977f4633d0d6e31d5d17e275712bc78a01c79`
- Test commit: `0c7977f4633d0d6e31d5d17e275712bc78a01c79`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 2; wall time 3.5 to 15.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 82 | 1 | 15.6 | 4 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/0c9fe7e3-181f-43ed-8733-8e57e366a9d6) |
| 2 | fail | 20 | n/a | 3.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/468d8048-4ec8-44a2-8258-b49e2abde03a) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `package.json restricts os to darwin and node to >=20; on Linux+Node18 the project cannot install`
- 10 min: `safari-helper Mach-O binary cannot run on Linux; child process loops restarting forever, hanging tests`
- 5 min: `jsdom v29.1.1 dependency @exodus/bytes is ESM-only; Node 18 cannot require() it, breaking 6 jsdom tests`
- 10 min: `MCP SDK StreamableHTTP transport uses bare crypto.randomUUID() unavailable in Node 18 ESM; transport-http.test.mjs fails`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
