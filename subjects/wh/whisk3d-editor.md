# Whisk3D-Editor

**Verdict: runs.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Dante-Leoncini/Whisk3D-Editor, licensed MIT, written in C++.

Evidence and recordings: https://argusic.com/subject/whisk3d-editor

## Pinned environment

- Project commit: `f136697b59cfed5b3444833ff0a4731d7e3d17f8`
- Test commit: `f136697b59cfed5b3444833ff0a4731d7e3d17f8`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 23.9 to 62.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 92 | 61 | 62.7 | 5 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/488b7021-5cf7-4965-bb50-e8e776a3e6a6) |
| 2 | pass with mocks | 92 | 34.5 | 23.9 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/0b7f38e5-e9e5-4df2-b5bd-6d3bb8218a80) |

## What was observed on a clean machine

Attempt 1:

- 30 min: `No system OpenGL/GLX/GLU dev headers (GL/gl.h, glu.h, glx.h, glext.h): only runtime libs present, libgl1-mesa-dev missing and uninstallable without root`
- 8 min: `Linker failed: -lGLU not found because only versioned libs (libGL.so.1, libGLU.so.1, libGLX.so.0) exist; -dev symlinks absent`
- 8 min: `381-editor test scripts expect Spanish object names (Cubo, Plano) but app defaulted to English because LC_ALL=C.UTF-8 overrides LANG in the locale detection`
- 5 min: `17 compilegame tests fail: exported game project build needs system SDL2 dev (SDL2Config.cmake/FindSDL2.cmake), only the editor's bundled SDL2 exists; apt install blocked (no root)`
- 5 min: `~19 rendering/UI/touch/memory tests fail in offscreen software-GL driver: pixel-diff (scenepx/rtdiff/rtdenoiser/raytracer/framingpx/mat_lineas/lente/sombra_z/luz_area), touchtest, gizmo, outliner, material panel IOR/Transmision props, and a`

Attempt 2:

- 15 min: `Missing X11, OpenGL, and GLU development headers (libgl1-mesa-dev, libglu1-mesa-dev, mesa-common-dev, libx11-dev, libxcb1-dev, libxfixes-dev, libxrender-dev, etc.)`
- 5 min: `SDL2 X11 XGenericEventCookie typedef conflict with newer X11 headers`
- 5 min: `SDL2 static library dependencies not propagated to whisk3d linker (missing Xrender, Xfixes X11 libs)`
- 5 min: `SDL2's check_c_source_compiles for OpenGL/GLX detection failed due to missing CMAKE_REQUIRED_INCLUDES in subdirectory scope`
- 2 min: `GLU library not found during linking (linker used -lGLU without proper -L path)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
