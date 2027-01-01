# stealth-browser-mcp

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/vibheksoni/stealth-browser-mcp, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/stealth-browser-mcp

## Pinned environment

- Project commit: `3748ec4a9ea89a871db8cd4f53302dde66594604`
- Test commit: `3748ec4a9ea89a871db8cd4f53302dde66594604`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 4.3 to 20.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 14.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/bfc1d79b-a556-4e53-872e-5e87af76aa05) |
| 2 | fail | 20 | n/a | 20.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/c25e96d3-8b3d-45e3-bd3f-3098d73f8cb0) |
| 3 | pass | 100 | 2.5 | 4.3 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/9c9aa5b6-8c9a-4d50-b35f-869f994591a8) |

## What was observed on a clean machine

Attempt 3:

- 6 min: `No browser binary found (no Chrome/Chromium/Edge installed)`
- 0.5 min: `BrowserManager.list_running_instances does not exist (AttributeError in integration script)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
