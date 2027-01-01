# Rhine-Music-Database

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Rhine-Music-Database/Rhine-Music-Database, licensed MIT, written in C.

Evidence and recordings: https://argusic.com/subject/rhine-music-database

## Pinned environment

- Project commit: `5842a7178df319bd5a03a080e219bffce7481ae9`
- Test commit: `5842a7178df319bd5a03a080e219bffce7481ae9`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 24.6 to 38.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 31 | 38.9 | 7 | 7 | standard | not yet reviewed | [run](https://argusic.com/run/9adb1367-a4ff-4ece-9eb3-7d6996486605) |
| 2 | pass | 100 | 22 | 24.6 | 8 | 8 | standard | not yet reviewed | [run](https://argusic.com/run/b08e6e10-7ea5-468f-8660-9dd81af2b647) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Qt 6.12 not available in system repos (only Qt 6.4.2 on Ubuntu 24.04)`
- 2 min: `Missing OpenGL dev headers/libraries (libgl-dev, libegl-dev, libglx-dev, libgles-dev)`
- 1 min: `Missing Vulkan headers for Qt6Gui dependency WrapVulkanHeaders`
- 1 min: `Missing XKB library (libxkbcommon.so) needed by Qt6GuiPrivate`
- 2 min: `Missing resource files (glyphs, models, fonts) at output/resources`
- `6 of 69 tests failed (qt_offline, qt_glyphs_regression, qt_disc_label_cache_regression, qt_native_hud_regression, qt_modern_player_bar_regression, qt_mv_regression)`

Attempt 2:

- 2 min: `Node.js v18.19.1 too old (requires ^20.19.0 || ^22.13.0 || >=24)`
- 4 min: `Qt 6.12 development libraries not found (system has Qt 6.4.2 runtime only)`
- 3 min: `OpenGL development headers (libgl-dev) not installed`
- 2 min: `XKB development headers not found`
- 1 min: `Vulkan headers not found`
- 1 min: `libGL.so symlink pointed to non-existent libGL.so.1 in extract dir`
- 1 min: `npm dev dependency esbuild not installed (npm ci --omit=dev skipped it)`
- 2 min: `Missing resource files (misans-glyphs.json) causing test failures`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
