# openjk-star-wars-jedi-engine

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Moth34342/openjk-star-wars-jedi-engine, licensed MIT, written in C++.

Evidence and recordings: https://argusic.com/subject/openjk-star-wars-jedi-engine

## Pinned environment

- Project commit: `a0e334a3f20bdc7a1175db40037aadb9f8b67d40`
- Test commit: `a0e334a3f20bdc7a1175db40037aadb9f8b67d40`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 14.7 to 14.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 15 | 14.8 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/6ae44206-65b5-4ab4-b014-917da08ef223) |
| 2 | pass | 100 | 14 | 14.7 | 7 | 7 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/dd3a3a73-b4b2-4957-92f7-515f69ca326a) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Project name hyphens in C identifiers cause compilation errors in multiple files (unzip.c, cg_public.h, sys_main.cpp, q_shared.h)`
- 7 min: `Missing OpenGL, SDL2, X11 development headers (no root access to install packages)`
- 1 min: `Missing LICENSE.txt symlink (file is named LICENSE)`
- 1 min: `libpng bundled library cannot find zlib.h`
- 1 min: `Duplicate GL constant definitions between stub gl.h and project's glext.h`

Attempt 2:

- 0.5 min: `CMake found no LICENSE.txt (was LICENSE, not LICENSE.txt) - fixed with symlink`
- 3 min: `Missing dev packages for SDL2, OpenGL, OpenAL, X11, libpng, zlib, libjpeg, libasound - downloaded .deb packages and extracted to sysroot`
- 0.5 min: `Bundled libpng CMakeLists.txt only added zlib include path on WIN32, not Linux`
- 1 min: `C++ identifiers in source contain hyphens from bulk project rename (e.g. CG_openjk-star-wars-jedi-engine_MENU_PAINT, openjk-star-wars-jedi-engine_minizip_malloc)`
- 1 min: `Bundled SDL2 Windows .lib used instead of system SDL2 on Linux`
- 0.5 min: `Debian SDL2_config.h uses Debian-specific indirection to _real_SDL_config.h in arch-specific directory`
- 1 min: `Downloaded .deb dev packages had broken symlinks (pointing to non-existent .so.1 targets)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
