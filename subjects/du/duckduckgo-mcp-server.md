# duckduckgo-mcp-server

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/nickclyde/duckduckgo-mcp-server, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/duckduckgo-mcp-server

## Pinned environment

- Project commit: `8182af3f2295017ca90527a924f48147fbf18d5b`
- Test commit: `8182af3f2295017ca90527a924f48147fbf18d5b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 1.3 to 2.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.15 | 1.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/c13015b6-05a3-4413-bdd4-a8d36af2f7e5) |
| 2 | pass | 100 | 8 | 2.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/7c9ee067-6758-4314-bf09-924b2846a0c4) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
