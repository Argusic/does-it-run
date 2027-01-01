# video-agent-skills

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Melvynx/video-agent-skills, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/video-agent-skills

## Pinned environment

- Project commit: `ac7a3025ac407be3c00ce777e5e08bf7eca1f136`
- Test commit: `ac7a3025ac407be3c00ce777e5e08bf7eca1f136`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 9.9 to 15.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 27 | 9.9 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/9afd98e7-98eb-4a49-a0ba-713f7b998399) |
| 2 | pass | 100 | 15 | 15.1 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/bbab38d3-92be-416b-aa51-a59e918bbc64) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node 18 is installed but the render engine requires Node 20+`
- 2 min: `Chromium not found on system`
- 5 min: `whisper.cpp not installed`

Attempt 2:

- 2 min: `Node 18 is installed but the engine requires Node 20+`
- 3 min: `No Chrome/Chromium installed on system`
- 1 min: `music.mjs used import.meta.dirname (Node 21+ feature)`
- 1 min: `whisper.cpp not installed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
