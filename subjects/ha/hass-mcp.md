# hass-mcp

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/voska/hass-mcp, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/hass-mcp

## Pinned environment

- Project commit: `e05bfde09d275f1bc2be2e2de6ba650d56333968`
- Test commit: `e05bfde09d275f1bc2be2e2de6ba650d56333968`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 2.3 to 2.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 2 | 2.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/30b74c03-d428-413c-963b-d15c23a2441b) |
| 2 | pass with mocks | 92 | 1 | 2.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/5f48dd66-86f9-40cf-97ec-9d954a99b137) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
