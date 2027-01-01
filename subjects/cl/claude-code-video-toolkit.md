# claude-code-video-toolkit

**Verdict: runs.** Argusic Score 94 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/digitalsamba/claude-code-video-toolkit, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/claude-code-video-toolkit

## Pinned environment

- Project commit: `f91608aa3750304195322387515e8284ca617f0b`
- Test commit: `f91608aa3750304195322387515e8284ca617f0b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 7.4 to 16.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 90 | 12 | 16.4 | 2 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/178e078f-6f40-4816-b2a5-05ab26c76655) |
| 2 | pass with mocks | 92 | 7.2 | 7.4 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/7fd1d688-8b23-4dfb-87a4-f61ef194c843) |
| 3 | pass | 100 | 14 | 13.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/7452c4d8-3fd3-4a81-a67b-75dd274b3861) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `scripts/migrate_to_codex.py: write_text function referenced but not defined in _migrate_common.py, causing NameError`
- `product-demo template render fails: missing public/audio/background-music.mp3 (expected , template needs user assets)`

Attempt 2:

- 2 min: `migrate_to_codex.py uses undefined write_text() function on lines 296 and 332`
- 2 min: `migrate_to_kiro.py has the same write_text bug on line 307`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
