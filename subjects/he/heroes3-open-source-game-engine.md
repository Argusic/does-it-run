# heroes3-open-source-game-engine

**Verdict: could not verify.** Argusic Score 80 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Dusk4906/heroes3-open-source-game-engine, licensed MIT, written in C++.

Evidence and recordings: https://argusic.com/subject/heroes3-open-source-game-engine

## Pinned environment

- Project commit: `252b5f9f960b36856ae0fca68072a3eb6d206cef`
- Test commit: `252b5f9f960b36856ae0fca68072a3eb6d206cef`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible
- Valid runs: 2; wall time 34.7 to 61.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 80 | 90 | 61.3 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/dedf2e68-a5d8-4883-8b14-b2af3718e233) |
| 2 | fail | 80 | 34 | 34.7 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/ecd81ca2-3598-45c5-8050-cb20f8ae0898) |

## What was observed on a clean machine

Attempt 1:

- 10 min: `Submodule 'dependencies' could not be cloned from GitHub (auth required)`
- 5 min: `CMake function names with hyphens (heroes3-open-source-game-engine_print_important_variables) not supported by CMake 3.28`
- 15 min: `C preprocessor defines with hyphens (heroes3-open-source-game-engine_WINDOWS) not supported by GCC`
- 15 min: `Class/enum names with hyphens in C++ code not supported by GCC`
- 5 min: `luajit static library not compiled with -fPIC, can't link into shared library`
- 5 min: `SDL2 config header missing due to Debian multi-arch indirection`

Attempt 2:

- 2 min: `CMake 3.28+ rejects hyphens in function/macro names`
- 1 min: `C preprocessor rejects hyphens in macro names and -D definitions`
- 5 min: `C++ identifiers contain hyphens which GCC 13 rejects`
- 3 min: `Missing git submodules (test/googletest, client/lib/discord-presence)`
- 2 min: `Static LuaJIT/ZLIB libs not compiled with -fPIC`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
