# supertux

**Verdict: runs.** Argusic Score 70.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/SuperTux/supertux, licensed GPL-3.0, written in C++.

Evidence and recordings: https://argusic.com/subject/supertux

## Pinned environment

- Project commit: `7852251d827f576fcc918c2a8d23c781bc28b2ad`
- Test commit: `7852251d827f576fcc918c2a8d23c781bc28b2ad`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible, real run
- Valid runs: 3; wall time 16 to 28.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 18 | 28.8 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/611cb9e9-f343-4119-a8ee-17f7dfda0f30) |
| 2 | fail | 20 | n/a | 27.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/96483e6d-737e-4a0e-b85c-4a12e863d1df) |
| 3 | pass | 100 | 18 | 16 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/30d2d215-8dbe-4e88-bf24-6df83e98a320) |

## What was observed on a clean machine

Attempt 1:

- 15 min: `Missing system development packages (SDL3, libpng, zlib, freetype, fmt, glm, physfs, openal, glew, libcurl, libogg, libvorbis)`
- 1 min: `SDL3_ttf required SDL3 >= 3.2.6 but built SDL3 was 3.2.4`
- 1 min: `GLEW build failed due to missing OpenGL headers and auto-generated sources`
- 0.5 min: `SDL3_image pkg-config file not installed after build`
- 0.5 min: `glm cmake config had broken relative path for include dirs`

Attempt 3:

- 8 min: `No system SDL3 packages available (project requires SDL3, only SDL2 present in Ubuntu 24.04)`
- 3 min: `Missing -dev packages for dependencies (no root access for apt install)`
- 1 min: `Curl headers not in standard include path (curl/curl.h in x86_64-linux-gnu subdir)`
- 1 min: `Linker could not find shared libraries (pkg-config -L paths not propagated)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
