# huashu-art-motion

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/alchaincyf/huashu-art-motion, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/huashu-art-motion

## Pinned environment

- Project commit: `9ff59339f934e08483ba0a5b1db20f4c2c421b35`
- Test commit: `9ff59339f934e08483ba0a5b1db20f4c2c421b35`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 7.9 to 15 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 15 | 15 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/f8620401-51ec-4cd4-b42a-a8dabfc5322a) |
| 2 | pass | 100 | 2 | 9.3 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/cc1e5689-7eaf-4ddd-962b-cb8892b0caab) |
| 3 | pass | 100 | 2 | 7.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/488db451-0ee3-4c8b-be37-de1254572571) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `uv not pre-installed in container`
- 4 min: `Playwright Chromium browser not installed`
- 3 min: `Python dependencies missing for test suite (requests, Pillow, numpy, opencv-python-headless)`

Attempt 2:

- 0.5 min: `Missing Python packages: requests, Pillow`
- 1 min: `Missing Python packages: numpy, opencv-python, playwright`
- 0.5 min: `Missing Playwright Chromium browser`

Attempt 3:

- 0.9 min: `Missing uv package manager`
- 0.5 min: `Missing Python packages (playwright, pytest, pillow, requests)`
- 1 min: `Playwright Chromium browser not installed (only Playwright Python package)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
