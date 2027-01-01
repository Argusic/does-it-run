# prism-desktop

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/lasselian/prism-desktop, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/prism-desktop

## Pinned environment

- Project commit: `d7cbf16660b2cbd8f3fcd32e3b8babdb7570afc6`
- Test commit: `d7cbf16660b2cbd8f3fcd32e3b8babdb7570afc6`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 18.5 to 60.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 8 | 60.3 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/48bd4527-3877-420a-8c93-7f15b3e99196) |
| 2 | pass | 100 | 13 | 18.5 | 1 | 1 | standard | reviewed on 2026-12-28 | [run](https://argusic.com/run/eb5204ae-5283-434b-9b8f-aff17e6a8954) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `evdev package failed to build from source (missing python3-dev headers, no root to install)`
- 3 min: `core/build_info.py: subprocess.CREATE_NO_WINDOW referenced unconditionally on Linux, crashes when test monkeypatches sys.platform to 'win32'`
- 2 min: `test_dashboard_button_painter: climate label has \n (word-wrap) in Qt 6.12 vs expected single-line 'Thing 18.5°'`
- 3 min: `test_overlays: test_robot_overlay_invalid_battery_and_hover flaky in offscreen mode , qtbot.mouseMove doesn't reliably deliver event to child widget`
- `242 render_snapshot_test failures , pixel baselines mismatch Qt 6.12 vs baseline-generating environment`

Attempt 2:

- 7 min: `evdev Python C extension failed to build: missing Python.h and pyconfig.h headers (no python3-dev / libpython3.12-dev installed)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
