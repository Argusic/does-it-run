# engine

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/g3n/engine, licensed BSD-2-Clause, written in Go.

Evidence and recordings: https://argusic.com/subject/engine

## Pinned environment

- Project commit: `83026d7a122877e722885090410c002ffae6defc`
- Test commit: `83026d7a122877e722885090410c002ffae6defc`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 5.4 to 48.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 29 | 31.1 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/d892ecbd-e3f3-4a74-831e-67d9d87a3d87) |
| 2 | pass with mocks | 92 | 53 | 48.4 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/6e786d86-70c3-41b2-bbf0-84e56b0fffc8) |
| 3 | pass | 100 | 5 | 5.4 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/81efc334-2da2-47d9-826b-5410e0fc506a) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Go compiler not installed in container`
- 8 min: `Missing C -dev headers (X11, GL, OpenAL, Vorbis, etc.) at /usr/include`
- 2 min: `CGo include paths in audio packages pointed to /usr/include which lacks headers`
- 4 min: `Linker could not find -lGL, -lX11, etc. (no -dev .so symlinks)`
- 1 min: `Stray sources.go at repo root shadowed renderer/shaders/sources.go and caused 'undefined: ProgramInfo'`

Attempt 2:

- 5 min: `Go 1.22 compiler not pre-installed; extracted from .deb`
- 4 min: `Missing Go source packages for stdlib modules (strconv, sort, image, bufio, etc.)`
- 12 min: `Missing development headers: X11/Xlib.h, X11/X.h, GL/glx.h, AL/al.h, vorbis/codec.h, ogg/ogg.h, X11/extensions/Xrandr.h, X11/Xcursor/Xcursor.h, X11/extensions/Xrender.h, X11/extensions/XInput2.h, X11/extensions/Xinerama.h`
- 15 min: `cgo treats ptrdiff_t (GLsizeiptr typedef) as pointer type, causing 'cannot use _Ctype_long as unsafe.Pointer' in glVertexAttribPointer`
- 3 min: `Missing X11 extension headers Xge.h and Xfixes.h needed by XInput2.h`
- 4 min: `Linker cannot find -lGL, -lX11, -lXrandr, -lXxf86vm, -lXi, -lXcursor despite runtime .so files existing`

Attempt 3:

- 1 min: `Go compiler not found in container`
- 3 min: `Missing X11, GL, OpenAL, Vorbis development headers (xorg-dev libgl1-mesa-dev libopenal-dev libvorbis-dev)`
- 1 min: `Missing shared library symlinks for linker (-lGL, -lopenal, etc.)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
