# manim

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ManimCommunity/manim, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/manim

## Pinned environment

- Project commit: `637c86fd63af247eee6adde55fb9280a8e2ac422`
- Test commit: `637c86fd63af247eee6adde55fb9280a8e2ac422`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 16.3 to 32.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 14 | 20.3 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/8f39deb1-39ee-4b66-b3cf-06af1fd6c49a) |
| 2 | pass | 100 | 8 | 16.3 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/0ff9047d-86f6-4069-b530-c9581d3f8424) |
| 3 | pass | 100 | 8 | 32.2 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/4a5c0b43-d969-409a-ad07-10fbfcf4fcc8) |

## What was observed on a clean machine

Attempt 1:

- 11 min: `manimpango 0.7.0 requires pangocairo >= 1.30.0 but pkg-config files for cairo, pango, and their dependencies were missing from the container`
- 2 min: `pycairo 1.29.2 requires meson build system and Python.h`
- 1 min: `pytest hangs without --override-ini and -c /dev/null flags due to conftest.py creating OpenGL context and coverage plugin`

Attempt 2:

- 7 min: `pkg-config could not find pangocairo (missing libpango1.0-dev and related system headers)`
- 3 min: `manimpango 0.7.0 has no binary wheels for Linux x86_64; pip could not build it from source`
- 1 min: `Python.h not found when building manimpango`
- 1 min: `Linker could not find shared libraries (symlinks in dev packages pointed to relative paths)`
- `Latex/dvisvgm not installed on system`

Attempt 3:

- 8 min: `Missing -dev packages for pkg-config (libpango1.0-dev, libcairo2-dev, and ~20 transitive dev packages)`
- 1 min: `Missing Python.h header (libpython3.12-dev)`
- 1 min: `Missing .so symlink targets for linker`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
