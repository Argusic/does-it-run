# VideoHub

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/cacity/VideoHub, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/videohub

## Pinned environment

- Project commit: `c5706f04a1c320c8c3b27791d1f18c4166650937`
- Test commit: `c5706f04a1c320c8c3b27791d1f18c4166650937`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 8 to 8 minutes
- Methodology: version 1.4, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Run page |
|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 7.5 | 8 | 4 | 4 | [run](https://argusic.com/run/e92fbeb8-e07b-4ef5-a972-9783c7f94f8d) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Missing dependency scipy needed by src/meeting/engine.py resample()`
- 3 min: `test_series_downloads_keep_work_identity fails with '[Errno 36] File name too long' for very long Chinese titles`
- 0.5 min: `espeak-ng-loader package not found on PyPI (name mismatch: should be espeakng-loader)`
- `test_sanitize_path_hides_repo_and_home_prefixes fails on Linux because test uses Windows-style paths`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
