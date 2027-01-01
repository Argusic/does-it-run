# clips-studio

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ColinGPT9/clips-studio, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/clips-studio

## Pinned environment

- Project commit: `dad94630662029c77da856caeec19432a9c10867`
- Test commit: `dad94630662029c77da856caeec19432a9c10867`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 44.1 to 50.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 50.9 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/83bd44ac-ab2b-40b6-85a7-7f70e7b025e3) |
| 2 | pass with mocks | 92 | 18 | 44.1 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/57445220-d62e-49c6-a4b9-3daeb7fb03d0) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `System Python 3.12 has PEP 668 external environment protection preventing pip install`
- 1 min: `pytest not installed in venv`
- 5 min: `Server create_app() needs a config with 'paths' key, fails when called without proper setup`
- 4 min: `3 pre-existing test failures in test_binaries.py and test_scratch_cleanup.py , audit tests flagging vendor packages (ultralytics, torch, huggingface_hub, setuptools) for pattern violations that don't affect functionality`

Attempt 2:

- 2 min: `yt-dlp-ejs version pin (0.8.0) mismatched the installed yt-dlp (expects 0.9.0)`
- 8 min: `outro.py hardcoded %WINDIR%/Fonts/seguisb.ttf which does not exist on Linux`
- 1 min: `test_scratch_cleanup.py _sources() walked venv/ producing false positives`
- 2 min: `test_nothing_enters_a_platform_safe_zone: DejaVu Sans Bold is wider than Segoe UI Semibold, text extends 21px past the TikTok safe zone on a 1080px canvas`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
