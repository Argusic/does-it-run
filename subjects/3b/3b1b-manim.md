# 3b1b/manim

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/3b1b/manim, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/3b1b-manim

## Pinned environment

- Project commit: `fafa083a4fb274bba9cabde0b6e2f50ba6da0622`
- Test commit: `fafa083a4fb274bba9cabde0b6e2f50ba6da0622`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 10.1 to 10.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 9 | 10.1 | 6 | 6 | standard | reviewed on 2027-01-02 | [run](https://argusic.com/run/9d325045-eff4-4781-8e86-3b30579999f6) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `manimpango build failure: no pangocairo dev headers (libpango1.0-dev not installed)`
- 1 min: `manimpango build: missing Python.h (python3-dev not installed)`
- 1 min: `manimpango linker failure: .so symlinks in devroot pointed to missing .so.2 files`
- 1 min: `wgpu surface configure error in headless: OpenGL (llvmpipe) adapter does not support GLFW surface`
- `missing 'av' Python module for VideoMobject support`
- `LaTeX not installed in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
