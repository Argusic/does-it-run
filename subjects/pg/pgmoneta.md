# pgmoneta

**Verdict: runs.** Argusic Score 90 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/pgmoneta/pgmoneta, licensed BSD-3-Clause, written in C.

Evidence and recordings: https://argusic.com/subject/pgmoneta

## Pinned environment

- Project commit: `be594e442ee6dac3d76a97ee5ea8ee941bccbd83`
- Test commit: `be594e442ee6dac3d76a97ee5ea8ee941bccbd83`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 2; wall time 28 to 34.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 28 | 28 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/041c80a5-f3fb-468a-93bd-1e27028c65fc) |
| 2 | fail | 80 | 34 | 34.3 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/7d3b7a8e-486a-4c08-b8bd-b616d5ac5f95) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Missing -dev packages (libev-dev, liblz4-dev, libzstd-dev, libbz2-dev, libarchive-dev, libssh-dev, libyaml-dev, ncurses-dev)`
- 3 min: `Missing rst2man/docutils for man page generation`
- 1 min: `libev header triggers GCC strict-aliasing -Werror failures`
- 3 min: `ncurses linker script fails to resolve libncurses.so.6 and -ltinfo`
- 3 min: `COLOR_* macro conflict between utils.h (ANSI strings) and ncurses.h (integer constants) in walinfo.c`

Attempt 2:

- 8 min: `Missing -dev packages for libev, libzstd, lz4, libbz2, libarchive, libssh, libyaml, libsystemd, zlib, ncurses, check (no root on Ubuntu 24.04)`
- 3 min: `Missing runtime libs: libev4t64, libyaml-0-2, libnurses6, libtinfo6`
- 2 min: `ev.h strict-aliasing warnings treated as errors (-Werror)`
- 4 min: `COLOR_* macro redefinition between utils.h (ANSI strings) and ncurses.h (integer constants) in walinfo.c`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
