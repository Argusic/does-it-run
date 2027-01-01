# Antigravity-zh-CN

**Verdict: runs with mocks.** Argusic Score 56 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/MIMICTE/Antigravity-zh-CN, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/antigravity-zh-cn

## Pinned environment

- Project commit: `fd59274d939fbe3592c9c00344eceeff1cc84e31`
- Test commit: `fd59274d939fbe3592c9c00344eceeff1cc84e31`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 9.7 to 9.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | 5 | 9.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/4710b79c-f8a5-47fe-87c1-2b133e0a338f) |
| 2 | pass with mocks | 92 | 9 | 9.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/d3d36bf4-9239-4728-a217-cc85c333c5a1) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `The script refuses to run on Linux: '[错误] 当前仅支持 Windows 和 macOS 系统。' (line 11 of both scripts). This is by design per the README. No third-party credentials were required.`

Attempt 2:

- 5 min: `Script only supports win32 and darwin platforms; Linux not supported`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
