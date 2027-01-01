# glslViewer

**Verdict: runs.** Argusic Score 83.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/patriciogonzalezvivo/glslViewer, licensed BSD-3-Clause, written in C++.

Evidence and recordings: https://argusic.com/subject/glslviewer

## Pinned environment

- Project commit: `bd6c3c136da2a6e5d2097fbee3d35cd08672689f`
- Test commit: `bd6c3c136da2a6e5d2097fbee3d35cd08672689f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 6 to 12.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 13 | 6 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/ac5a01e6-5984-48cc-aff0-1d878249666c) |
| 2 | pass | 100 | 8 | 8.1 | 4 | 4 | standard | reviewed on 2026-12-26 | [run](https://argusic.com/run/5d3dccc8-e5cf-4dd3-bb9b-4a5db824531f) |
| 3 | fail | 50 | 27 | 12.6 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/b0680106-d344-497c-ad47-5e3c37d5ffdb) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `Git submodule deps/vera uses SSH URL but no SSH client available`
- 12 min: `No X11/Wayland/GL development headers installed (no root access for apt install)`
- 0.5 min: `Linker scripts in ncurses dev packages reference .so.6 files that don't exist in sysroot`

Attempt 2:

- 1 min: `VERA git submodule used SSH URL - couldn't clone`
- 5 min: `Missing X11 development headers (no root to apt install)`
- 0.5 min: `Missing libncurses.so.6 for linking`
- 0.5 min: `Broken .so symlinks pointing to non-existent versioned files in prefix`

Attempt 3:

- 1 min: `Submodule 'deps/vera' configured with SSH URL but SSH is not available in the container`
- 5 min: `VERA CMake found neither X11 nor Wayland development headers (xorg-dev / libwayland-dev not installed and no root to install them)`
- 18 min: `Missing system headers: xf86drm.h, xf86drmMode.h, gbm.h, EGL/egl.h, EGL/eglext.h, GLES2/gl2.h, GLES2/gl2ext.h, KHR/khrplatform.h`
- 1 min: `Missing .so dev symlinks for libdrm, libgbm, libEGL, libGLESv2`
- 1 min: `Runtime failure: No DRM/GBM device available in the container (no actual GPU hardware or /dev/dri nodes)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
