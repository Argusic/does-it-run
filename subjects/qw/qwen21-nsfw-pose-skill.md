# qwen21-nsfw-pose-skill

**Verdict: runs.** Argusic Score 70.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Arekejoker/qwen21-nsfw-pose-skill, licensed Apache-2.0, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/qwen21-nsfw-pose-skill

## Pinned environment

- Project commit: `5fa2aa12ebbc106fbf32aa3e05c87f613303aa2c`
- Test commit: `5fa2aa12ebbc106fbf32aa3e05c87f613303aa2c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run, run with mocked services
- Valid runs: 3; wall time 7.6 to 31.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 7.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/25318b89-4f64-4ec6-ab62-57ee4f3fd1f0) |
| 2 | pass | 100 | 32 | 31.7 | 1 | 1 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/fd675658-3742-42a5-a07c-b3e7d2c741ff) |
| 3 | pass with mocks | 92 | 16 | 16.7 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/1898beab-489b-4a0f-a0b0-4a9ce9a8f2ba) |

## What was observed on a clean machine

Attempt 2:

- 3 min: `Default NSFW LoRA from Civitai (model 2986844) requires login with HTTP 401`

Attempt 3:

- 2 min: `doctor.py used deprecated /system_stats endpoint (ComfyUI v0.50.0 moved it to /api/system_stats)`
- 7 min: `Background ComfyUI process killed between shell sessions; port 8188 held by zombie processes`
- 3 min: `VNCCS_Utils custom node not installed (route 04 optional)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
