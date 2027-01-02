# TradingAgents

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/TauricResearch/TradingAgents, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/tradingagents

## Pinned environment

- Project commit: `d25ed9596a620534371509bad36966af32d732e0`
- Test commit: `d25ed9596a620534371509bad36966af32d732e0`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 1; wall time 2.3 to 2.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 2 | 2.3 | 3 | 3 | standard | reviewed on 2027-01-02 | [run](https://argusic.com/run/02fa17b4-b463-4dde-a6f5-eb532f32ebc7) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `System Node.js v18.19.1 is below the project's requirement of >= 22, causing npm engine warnings`
- 0.5 min: `Bun binary from npm package was not on PATH after install`
- 1 min: `No real API keys available for the default Tauric model provider`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
