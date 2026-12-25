# crosspoint-reader

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/crosspoint-reader/crosspoint-reader, licensed NOASSERTION, written in C++.

Evidence and recordings: https://argusic.com/subject/crosspoint-reader

## Pinned environment

- Project commit: `5bfaf7bdbd847c475cad96771603b23866e83ac2`
- Test commit: `5bfaf7bdbd847c475cad96771603b23866e83ac2`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 11.5 to 35.7 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 7 | 35.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/f66d1aac-b77f-47d3-9eec-461fb6716909) |
| 2 | pass | 100 | 18 | 18.3 | 2 | 2 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/d8e778b6-b10e-4b59-8f16-2efe89d25168) |
| 3 | fail | 20 | n/a | 11.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/3d79e27a-dbd6-434f-82a7-8f0b20d7a50f) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `content_opf_parser/CMakeLists.txt used find_package(EXPAT REQUIRED) but libexpat1-dev headers not installed`
- 1 min: `chapter_html_slim_parser/CMakeLists.txt linked system expat but headers not available`
- 15 min: `PlatformIO firmware build (default env) failed: Missing toolchain directory 'None'`

Attempt 2:

- 4 min: `libexpat1-dev not installed; test build failed configuration due to missing EXPAT system package`
- 10 min: `ESP32-C3 firmware build failed at linking: ModuleNotFoundError for SCons.Tool.FortranCommon`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
