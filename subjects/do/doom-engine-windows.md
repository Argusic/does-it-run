# doom-engine-windows

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Kite725/doom-engine-windows, licensed MIT, written in C++.

Evidence and recordings: https://argusic.com/subject/doom-engine-windows

## Pinned environment

- Project commit: `3d63888d6ecc2709ecbc6140ea3b2ca08cb80981`
- Test commit: `3d63888d6ecc2709ecbc6140ea3b2ca08cb80981`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 21.3 to 44.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 22 | 21.3 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/8c873434-2953-4748-875b-06a656c01153) |
| 2 | pass | 100 | 68 | 44.2 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/4b813ed9-eb42-4881-8561-6e4eb16faaae) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Missing build dependencies: libsdl2-dev, libglib2.0-dev, libvpx-dev, X11 dev packages, and several others not installed in container`
- 2 min: `pkg-config GLIB-2.0 found but cmake could not resolve library path; .pc files had prefix=/usr but files were in /tmp/staging/usr`
- 3 min: `C/C++ identifiers with hyphens: source files had 'doom-engine-windows' in parameter names, macros, and enum values, which is invalid C++ syntax`
- 7 min: `Transitive library linking failures: static SDL2 and X11 required many additional libraries (xcb, Xext, Xau, Xdmcp, wayland, pulse, alsa, gbm, samplerate, Xcursor, libdecor)`

Attempt 2:

- 20 min: `Missing development headers for SDL2, GLib, X11, XCB, VPX, and X extensions`
- 10 min: `CMake configure failed: glib-2.0 not found via pkg-config because .pc files had hardcoded /usr prefix`
- 15 min: `C++ identifiers with hyphens ('doom-engine-windows') cause compilation errors: xx() macro, function parameters, #define, add_definitions, enum cases`
- 15 min: `Linking failed: static .a libraries cached from earlier configure runs, missing transitive dependencies`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
