# LumixEngine

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/nem0/LumixEngine, licensed MIT, written in C++.

Evidence and recordings: https://argusic.com/subject/lumixengine

## Pinned environment

- Project commit: `c1d6f677101b892d3f28f2f15a3e5495d04f107b`
- Test commit: `c1d6f677101b892d3f28f2f15a3e5495d04f107b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 1.7 to 77.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 1.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/adb24309-982b-457b-9469-21ec1f4c6fd3) |
| 2 | pass | 100 | 0 | 77.4 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/4bd4e8d0-266e-4d69-b880-182bce79e3e9) |
| 3 | pass | 100 | 17 | 17.9 | 8 | 8 | standard | reviewed on 2026-12-28 | [run](https://argusic.com/run/871b46f0-cf09-4d1a-805c-1c85cf96d592) |

## What was observed on a clean machine

Attempt 2:

- `Hardcoded absolute paths in tests.make LINKCMD pointed to wrong filenames (libbz2.so.1.0.4 vs libbz2.so)`
- `Missing HashFunc<Path> specialization in engine_hash_funcs.h caused undefined references`
- `Empty libPhysX.a (8 bytes archive header) and missing libpng/brotli symbols needed by Freetype static lib`

Attempt 3:

- 8 min: `Missing X11/GTK/GL/Vulkan/ALSA development headers`
- 3 min: `pkg-config dependency resolution failed for gtk+-3.0 due to missing proto packages and transitive .pc files`
- 2 min: `Static .a libraries from dev packages took priority over system .so causing cascading undefined symbol errors`
- 1 min: `StudioApp::create() called with no args but expects IAllocator&`
- 1 min: `Missing gtk/gobject library transitive dependencies in genie.lua link lines`
- 1 min: `Missing isAppForeground() and getClipboardText() implementations in Linux os.cpp`
- 0.5 min: `Test project failed to generate when evox was disabled`
- 0.5 min: `Undefined references to anim::Controller::TYPE, PropertyAnimation::TYPE, Clip::TYPE from evox bindings`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
