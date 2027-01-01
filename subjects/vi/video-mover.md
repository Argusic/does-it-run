# video-mover

**Verdict: runs.** Argusic Score 90 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/toki-plus/video-mover, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/video-mover

## Pinned environment

- Project commit: `726ba6c5cb4e3c27ddc911fb61d73a7fa63de56e`
- Test commit: `726ba6c5cb4e3c27ddc911fb61d73a7fa63de56e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 2; wall time 14.2 to 26.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 26.1 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/78231cd7-66dd-4788-95c6-f398dc50966c) |
| 2 | fail | 80 | 14 | 14.2 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/0f8953d3-9745-41c1-8238-7287a4385dcb) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `pywin32 not available on Linux`
- 1 min: `f2 CLI not in subprocess PATH`
- `f2 0.0.1.7 bug: TokenManager.gen_real_msToken() called at module import time, crashes on first use without real TikTok credentials/network`
- `biliup 1.3.8 package has different API (imports as stream_gears, no biliup.plugins module)`

Attempt 2:

- 2 min: `pywin32 not available on Linux (Windows-only package)`
- 5 min: `f2 TikTok msToken generation requires real TikTok API access at import time, blocking app startup`
- 3 min: `f2 date interval parsing fails with time-component format from main.py (YYYY-MM-DD HH-MM-SS)`
- `Dedup/dedup.py watermark asset path is relative to CWD, not script directory`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
