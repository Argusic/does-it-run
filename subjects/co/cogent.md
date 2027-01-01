# cogent

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/cogentcore/cogent, licensed BSD-3-Clause, written in Go.

Evidence and recordings: https://argusic.com/subject/cogent

## Pinned environment

- Project commit: `5db9d4415e5f93cb78c33c5f267be22a8cd08ab8`
- Test commit: `5db9d4415e5f93cb78c33c5f267be22a8cd08ab8`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 8.6 to 14 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 9 | 8.6 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/a31e8151-52f0-4a20-8d71-63255ec868b0) |
| 2 | pass | 100 | 39 | 14 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/d2ca654d-27e1-481e-b92e-6f6a7b978e4a) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `core setup requires sudo (sudo: command not found) to apt install system packages`
- 4 min: `GUI build failed: wayland-client-core.h (and other X11/GL dev headers) missing`
- 1 min: `link failed: cannot find -lGL (no libGL.so symlink)`
- 3 min: `marbles/settings/taskmanager panicked in WebGPU surface init: no GPU adapter available`

Attempt 2:

- 2 min: `Missing Go binary`
- 5 min: `Missing Wayland dev headers (wayland-client-core.h, xkbcommon.h)`
- 8 min: `Missing X11 dev headers (Xlib.h, Xrandr.h, Xrender.h, etc.)`
- 5 min: `Xge.h and Xfixes.h missing from extracted x11proto-dev; PointerBarrier undefined`
- 3 min: `Shape constants (ShapeInput, ShapeSet) not defined in shapeconst.h`
- 2 min: `Linker could not find -lGL`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
