# file-commander

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/VioletGiraffe/file-commander, licensed Apache-2.0, written in C++.

Evidence and recordings: https://argusic.com/subject/file-commander

## Pinned environment

- Project commit: `84f7acd8f0ae64fc3d5ef9fb7d5c82ad9ffa68e6`
- Test commit: `84f7acd8f0ae64fc3d5ef9fb7d5c82ad9ffa68e6`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 2; wall time 12.9 to 22.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 13 | 12.9 | 5 | 5 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/204c31c1-edbd-4cc7-88e3-0d9d4e4da89a) |
| 2 | fail | 20 | n/a | 22.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/13247e8e-3cef-4570-bf4f-d5bb4ffe0228) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Qt 6.4.2 runtime libs installed but no dev packages or qmake; needed Qt 6.8+`
- 1 min: `Empty git submodule directories needed initialization`
- 3 min: `ncursesw development package not found (no root access)`
- 1 min: `-lGL not found for linking Qt widget tests`
- 2 min: `fcterm linking failed: libtinfo.so.6 missing from command line`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
