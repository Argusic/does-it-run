# portable-hermes-agent

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/aivrar/portable-hermes-agent, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/portable-hermes-agent

## Pinned environment

- Project commit: `14ae73027a78b26db11cf09865fdc2ad7967629a`
- Test commit: `14ae73027a78b26db11cf09865fdc2ad7967629a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 19 to 43.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 19 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/da8f1f20-6dac-4365-91d1-f69409ad4564) |
| 2 | pass | 100 | 0.4 | 43.6 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/f62b6515-b1c2-422c-8dba-c7b95c365e8c) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `tkinter module not found (system package missing)`
- 2 min: `agent-client-protocol 1.1.0 resolved from PyPI instead of pinned 0.9.0; broke ACP schema imports`
- 1 min: `aiohttp not included by [dev] extra; gateway tests without it skipped`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
