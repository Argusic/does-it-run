# printfilm

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/yi1108/printfilm, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/printfilm

## Pinned environment

- Project commit: `cdcd1f73d6671544b13716ca8d0c5ef1d76e11e7`
- Test commit: `cdcd1f73d6671544b13716ca8d0c5ef1d76e11e7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 4.2 to 21.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 13 | 13.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/ad997deb-ddba-4a7f-90f9-99772e2920f1) |
| 2 | pass | 100 | 21 | 21.5 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/fa3a8c15-b735-48aa-aa07-c5316dd94b49) |
| 3 | pass | 100 | 3 | 4.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/39861e5a-ca4c-4b2a-9af6-45dda0c14223) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `test_fragment_video_estimate: billing estimates assumed 2x ratio between 480p and 720p for seedance-2-5, but VENDOR_VIDEO_YUAN_5S_BY_RES has 3.36 vs 7.56 (2.25x)`
- 1 min: `test_kepu_phase_billing: same 2x ratio assumption in HD doubles 480p preview test`
- 1 min: `test_kepu_shot_edit_demote: narration edit demotion expected SCRIPT_READY but code correctly returns VIDEO_READY (videos still valid, only audio needs refresh)`

Attempt 2:

- `4 pre-existing test failures due to updated VENDOR_VIDEO_YUAN_5S_BY_RES pricing (seedance-2-5 720p changed from ~5.04 to 7.56 yuan) - tests assert old 336 fen diff value: test_fragment_video_estimate_720p_doubles_480p, test_videos_estimate_`
- `Frontend cannot build (Vite 8 requires Node 22+ for styleText from node:util; container has Node 18.19.1)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
