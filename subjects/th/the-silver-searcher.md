# the_silver_searcher

**Verdict: runs.** Argusic Score 98.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ggreer/the_silver_searcher, licensed Apache-2.0, written in C.

Evidence and recordings: https://argusic.com/subject/the-silver-searcher

## Pinned environment

- Project commit: `a0c0ce7651f8010386d59e57b7096dd3f9adf1c8`
- Test commit: `a0c0ce7651f8010386d59e57b7096dd3f9adf1c8`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 4.9 to 13.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 96 | 4 | 6.3 | 5 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/352f9387-ffea-490a-be31-7345e7026360) |
| 2 | pass | 100 | 5 | 4.9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/ea0fdccc-f516-45e1-80af-e4ad8ba96162) |
| 3 | pass | 100 | 15 | 13.5 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/db2c1bf4-62f3-4cc5-a1eb-11f10cdc237a) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `autoconf, automake, aclocal, and m4 were absent and root is unavailable`
- 1 min: `PCRE1, zlib, and lzma development headers and pkg-config files were missing`
- 1 min: `Extracted autotools still referenced hardcoded /usr/share paths, and aclocal could not find pkg.m4`
- 2 min: `pthread_setaffinity_np returned EINVAL because ag used host CPU IDs outside the container cpuset, producing ERR lines and failing make test_big`
- 0.5 min: `make test_fail exits 2 because tests/fail/unicode_case_insensitive.t still fails for case-insensitive Unicode search`

Attempt 2:

- 3 min: `Missing build dependencies: automake, autoconf, m4, libpcre3-dev, liblzma-dev, zlib1g-dev`
- 1 min: `autotools build system failed due to hardcoded /usr/share paths in perl scripts and missing perl modules (Autom4te, Automake)`

Attempt 3:

- 8 min: `Autotools could not generate a working configure script , config.guess hangs`
- 3 min: `No root access , apt-get install unavailable`
- 3 min: `autotools scripts (aclocal, autom4te) hardcode /usr/share paths`
- 1 min: `off64_t not defined on Linux without _GNU_SOURCE`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
