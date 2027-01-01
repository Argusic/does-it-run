# agent-video-toolkit

**Verdict: runs.** Argusic Score 96.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/digitalsamba/agent-video-toolkit, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/agent-video-toolkit

## Pinned environment

- Project commit: `fb13fbdc2ecfa8a82f8a6d413416d497638f8cb3`
- Test commit: `fb13fbdc2ecfa8a82f8a6d413416d497638f8cb3`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 4.8 to 8.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 7.9 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/a7cde2d8-83ba-48a0-9267-cda4e8b1d4e2) |
| 2 | pass | 100 | 26 | 8.2 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/ded7ac8a-0cef-40eb-8abe-80fa20483768) |
| 3 | pass | 90 | 2.6 | 4.8 | 2 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/b7b875b0-da8e-4a23-b0b1-d2d51380310d) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `test_howto_timing.py: hardcoded frame counts assumed exact MP3 durations, but MP3 encoding adds ~0.056s padding making frame counts 32/62 instead of 30/60`
- 1 min: `test_lecture.py: assertAlmostEqual(places=3) on p02['clock']*fps vs master_start_frame failed because round(f0-pre_f)/fps,4)*30 ≈ 126.999 but master_start_frame=127 (0.001 diff exceeds places=3 tolerance of <0.0005)`
- 1 min: `test_video_job_hardening.py: test_cancel_stops_the_tool_the_worker_is_running , parent.wait(timeout=5) timed out because SIGTERM via killpg did not terminate the process group reliably in this container environment`

Attempt 2:

- 2 min: `test_one_episode_is_laid_out_at_the_top: expected phrase frames [18, 60] got [18, 62] due to MP3 encoder delay (ffmpeg anullsrc to MP3 inflates 1s to 1.056s)`
- 1 min: `test_a_folder_of_phrases_is_an_episode: expected frames 78 got 80, same MP3 encoder delay`
- 1 min: `test_a_join_is_crossed_by_one_move_keyed_alike_in_both_clips: assertAlmostEqual failed at places=3 (126.999 != 127, delta 0.001)`

Attempt 3:

- `test_howto_timing: anullsrc duration rounding causes off-by-2-frame errors (2 tests)`
- `test_lecture: float precision in frame calculation 127.0 != 126.999`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
