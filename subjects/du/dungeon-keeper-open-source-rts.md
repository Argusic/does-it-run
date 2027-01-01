# dungeon-keeper-open-source-rts

**Verdict: runs with mocks.** Argusic Score 56 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/pixel273594/dungeon-keeper-open-source-rts, licensed MIT, written in C.

Evidence and recordings: https://argusic.com/subject/dungeon-keeper-open-source-rts

## Pinned environment

- Project commit: `360e355c22c68bf67afc077377e6c1dcffaed85a`
- Test commit: `360e355c22c68bf67afc077377e6c1dcffaed85a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 2; wall time 5.1 to 23.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 25 | 23.8 | 7 | 7 | standard | not yet reviewed | [run](https://argusic.com/run/71af2fb3-e841-4361-a010-80524d147d48) |
| 2 | fail | 20 | n/a | 5.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/bb8109ea-ec00-4b95-8e27-bbbc128ae9e8) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `CMake function names with dashes not supported in CMake 3.28 (build/cmake/modules/Helpers.cmake and BuildTargets.cmake)`
- 10 min: `Missing development headers for OpenGL, X11, ALSA, FFmpeg, OpenAL, LuaJIT, spng, minizip, miniupnpc, natpmp, zlib, pulse, udev, alsa, libdrm, gbm, xrender, xcb`
- 3 min: `C preprocessor identifiers with dashes in include guards and macros (version.h, config_dungeon-keeper-open-source-rts.h, dungeon-keeper-open-source-rts.hpp)`
- 2 min: `C++ namespace with dashes (sound_manager.h, sound_manager.cpp)`
- 3 min: `Missing #include directives for config.h in several header/source files`
- 1 min: `Duplicate include guard DK_CONFIG_H in both config.h and config_dungeon-keeper-open-source-rts.h`
- 1 min: `Linker: -lOpenGL::GL literal and -lspng not found`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
