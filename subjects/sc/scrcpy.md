# scrcpy

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Genymobile/scrcpy, licensed Apache-2.0, written in C.

Evidence and recordings: https://argusic.com/subject/scrcpy

## Pinned environment

- Project commit: `04ef9f60945843dd14b3a10ae8c1c6d40d71a224`
- Test commit: `04ef9f60945843dd14b3a10ae8c1c6d40d71a224`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 6.6 to 6.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 28 | 6.6 | 3 | 3 | standard | reviewed on 2027-01-01 | [run](https://argusic.com/run/9ac0c1eb-966f-42da-b0e0-6bb7c5c614e3) |

## What was observed on a clean machine

Attempt 1:

- 12 min: `SDK dependency SDL3 not in Ubuntu 24.04 repos - only SDL2 available`
- 10 min: `FFmpeg/other -dev packages not installed (no root)`
- 1 min: `Initial meson/ninja not available`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
