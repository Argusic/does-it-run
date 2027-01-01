# ComfyUI-fal-API

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/gokayfem/ComfyUI-fal-API, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/comfyui-fal-api

## Pinned environment

- Project commit: `ef7c1214156b310d762c6456aedf26de62cc06c0`
- Test commit: `ef7c1214156b310d762c6456aedf26de62cc06c0`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 2.8 to 4.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 2.5 | 2.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/58be1747-e5d3-4abc-b1f8-4cfcdc8f2bef) |
| 2 | pass | 100 | 2.1 | 4.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/a6002dea-3bf0-4318-b70d-99e89ffdd60c) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
