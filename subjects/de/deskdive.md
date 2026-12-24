# DeskDive

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/lymvista/DeskDive, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/deskdive

## Pinned environment

- Project commit: `50f0b03a6792bba593bbe6c72013dd4a2f12b6db`
- Test commit: `50f0b03a6792bba593bbe6c72013dd4a2f12b6db`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 18.3 to 18.6 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 10 | 18.3 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/593b8953-88f3-4bbc-93b9-5a1b32b36d01) |
| 2 | pass | 100 | 15 | 18.6 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/bbffe093-8b24-486f-a073-9ab01e690e51) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `xvfb_short_clips_keep_their_duration test failed: AAC stream duration (2.002s) differed from H.264 stream duration (2.733s) by 0.73s, exceeding the 0.4s tolerance`

Attempt 2:

- 5 min: `xvfb_short_clips_keep_their_duration: audio-video duration tolerance too tight for containerized Xvfb (0.733s difference vs 0.4s tolerance)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
