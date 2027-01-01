# manim-voiceover

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ManimCommunity/manim-voiceover, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/manim-voiceover

## Pinned environment

- Project commit: `3dc0d95d2f1d9d0937872b3dd68c7b38c4dfc96a`
- Test commit: `3dc0d95d2f1d9d0937872b3dd68c7b38c4dfc96a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 2; wall time 10.2 to 12.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 10.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/80d5f59a-4389-4b9a-8c99-ca5645a2a822) |
| 2 | pass | 100 | 30 | 12.8 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/64022f54-fa9b-4438-b927-247f33a15849) |

## What was observed on a clean machine

Attempt 2:

- 15 min: `manimpango 0.6.1 required by manim has no manylinux wheels on PyPI and cannot build from source without python3-dev and pango/cairo dev headers (no root access)`
- 5 min: `pycairo required by manim has no binary wheel and fails to build without python3-dev`
- 3 min: `sox binary not installed; sox Python module requires sox binary at runtime`
- `4 test failures in test_prompt_missing_* tests`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
