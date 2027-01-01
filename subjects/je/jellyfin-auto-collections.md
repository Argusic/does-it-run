# Jellyfin-Auto-Collections

**Verdict: runs with mocks.** Argusic Score 56 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ghomasHudson/Jellyfin-Auto-Collections, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/jellyfin-auto-collections

## Pinned environment

- Project commit: `b0ba91c2742d61adc196131a2c1ad7996b52949d`
- Test commit: `b0ba91c2742d61adc196131a2c1ad7996b52949d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, run with mocked services
- Valid runs: 2; wall time 6 to 27 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 27 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/370122cc-0875-47ef-bb6a-c155a17eee6b) |
| 2 | pass with mocks | 92 | 0.5 | 6 | 3 | 3 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/1cf6d790-089f-4372-9278-6313f5c5cde6) |

## What was observed on a clean machine

Attempt 2:

- 0.5 min: `Python externally-managed-environment prevents system-wide pip install`
- 0.2 min: `test_letterboxd: test_get_list[jf_auto_collect/likes/films] fails because letterboxd plugin raises NotImplementedError for likes lists`
- 5 min: `main.py requires a running Jellyfin server for config validation and API calls`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
