# pydoll

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/autoscrape-labs/pydoll, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/pydoll

## Pinned environment

- Project commit: `c9b6e6c5cd145cd11519f37f6e4a41309f7ef8f1`
- Test commit: `c9b6e6c5cd145cd11519f37f6e4a41309f7ef8f1`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 4.7 to 26.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 26.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/163de91f-4aef-4bb4-8057-189c14138a53) |
| 2 | pass | 100 | 0.7 | 4.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/6845308f-616c-4790-88d6-29e6c8a92aea) |
| 3 | pass | 100 | 2.5 | 12.5 | 2 | 2 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/04cc2a4e-7863-427c-a4cd-6361b3d056ef) |

## What was observed on a clean machine

Attempt 3:

- 8 min: `No Chrome/Chromium browser binary installed in the container. Pydoll's Chrome._get_default_binary_location() searched hardcoded paths (/usr/bin/google-chrome, /usr/bin/google-chrome-stable) which didn't exist.`
- 4 min: `2 pre-existing test failures from Chrome 161 compatibility: WebGL extension ordering (WEBGL_shader_pixel_local_storage not expected) and 304 caching behavior (Chrome returns 200 instead of 304 for cached resources)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
