# youtube-dl

**Verdict: not yet verified.** Argusic Score 80 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ytdl-org/youtube-dl, licensed Unlicense, written in Python.

Evidence and recordings: https://argusic.com/subject/youtube-dl

## Pinned environment

- Project commit: `41b8560994f9c9a6d1591cd48e0b5d768634b100`
- Test commit: `41b8560994f9c9a6d1591cd48e0b5d768634b100`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible
- Valid runs: 1; wall time 5.7 to 5.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 80 | 0.5 | 5.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/80f95854-3a4a-49ef-b3e9-791de3c67970) |

## What was observed on a clean machine

Attempt 1:

- `test_unicode_literals fails due to venv editable-install artifact file lacking unicode_literals import`
- `test_write_annotations fails: test defines to_stderr = to_screen, but to_screen doesn't accept 'only_once' kwarg`
- `test_age_restriction and test_write_annotations fail due to real YouTube API requiring authentication for age-restricted content`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
