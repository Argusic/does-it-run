# dlss5-video-player

**Verdict: could not verify.** Argusic Score 10 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/2600th/dlss5-video-player, licensed MIT, written in C++.

Evidence and recordings: https://argusic.com/subject/dlss5-video-player

## Pinned environment

- Project commit: `8dfded2bc16477eb985d4d21575832bde07b3df0`
- Test commit: `8dfded2bc16477eb985d4d21575832bde07b3df0`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 6.4 to 17.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 0 | 0 | 6.4 | 2 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/5f53a222-e9c6-4650-9d5f-b2b5460eae83) |
| 2 | fail | 20 | 17 | 17.2 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/7d3e4053-4bd7-4689-94a3-f8b665d04b63) |

## What was observed on a clean machine

Attempt 1:

- `Project targets Windows x64 / D3D12 only (hard CMake FATAL_ERROR). Cannot build on Linux.`
- `DLSS SDK checkout missing (external/DLSS/). Not available in this container.`

Attempt 2:

- `Source compilation requires MSVC on Windows x64; CMakeLists.txt blocks non-Windows/non-MSVC builds. No MSVC in Linux container.`
- 5 min: `Cross-compilation with llvm-mingw patched past MSVC check, but CMAKE_MSVC_RUNTIME_LIBRARY, dumpbin.exe tests, and RC compiler issues remain.`
- 2 min: `apt cannot install packages (no root). Wine and mingw downloaded as portable builds.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
