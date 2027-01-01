# harlequin

**Verdict: runs.** Argusic Score 68.9 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/tconbeer/harlequin, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/harlequin

## Pinned environment

- Project commit: `5c463bf8b29e5d25f466ab48680b7c1bfb28e7a7`
- Test commit: `5c463bf8b29e5d25f466ab48680b7c1bfb28e7a7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 28.2 to 78.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 78.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/e3023990-1766-48a3-be23-5a2031bd6c3e) |
| 2 | pass | 100 | 2 | 41.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/b8dbc5e3-54a9-4eb5-b0e9-7e5eaf3cbce7) |
| 3 | pass | 86.67 | 25 | 28.2 | 3 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/aef6fb63-3409-4dc2-9a4d-3d82e7d5f821) |

## What was observed on a clean machine

Attempt 2:

- 3 min: `Locale en_US.UTF-8 not available in minimal container (only C/C.utf8/POSIX installed). Tests errored at setup with HarlequinLocaleError.`

Attempt 3:

- 5 min: `Locale en_US.UTF-8 not available in container; all test collection failed at session-scoped fixture`
- `TERM=dumb causes Rich to skip OSC-8 hyperlink escapes; test_the_reporting_url_is_a_clickable_link fails`
- `SVG snapshot tests fail in container due to different rendering (fonts, terminal dimensions)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
