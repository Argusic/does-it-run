# moai-cowork

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/modu-ai/moai-cowork, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/moai-cowork

## Pinned environment

- Project commit: `6bc6098ae963dae0679daaa39fc40316355bdb13`
- Test commit: `6bc6098ae963dae0679daaa39fc40316355bdb13`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.5 to 5.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 18 | 2.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/14dcbf20-5994-4e94-a184-97849b70496d) |
| 2 | pass | 100 | 5 | 5.2 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/016e5f51-9319-4987-8a5e-f1249dec52c8) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `moai-mcp-smartstore dev dependencies (pytest, pytest-asyncio, requests-mock) not installed by default uv sync`

Attempt 2:

- 3 min: `Missing Python test dependencies: pytest, httpx, mcp SDK, respx, etc.`
- 1 min: `mcp SDK v2.x installed which broke FastMCP imports from v1.x servers`
- 1 min: `Python packages (moai-mcp-*) not importable , tests could not find modules`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
