# deepwiki-mcp

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/regenrek/deepwiki-mcp, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/deepwiki-mcp

## Pinned environment

- Project commit: `d62d749629716a28905da5555922b6f93a654fbf`
- Test commit: `d62d749629716a28905da5555922b6f93a654fbf`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.1 to 4.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1.2 | 4.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/ad8489fe-8c1d-43da-bdf2-679cc7491285) |
| 2 | pass | 100 | 1 | 2.1 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/a68f88e7-189d-4cf2-a6f1-295ad2220d10) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `MCP tool handler returned plain objects instead of CallToolResult format`
- 1 min: `Test expected tool name 'deepwiki.fetch' but actual is 'deepwiki_fetch'`
- 1 min: `Crawler depth test treated html (Record<string,string>) as a string`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
