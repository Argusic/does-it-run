# pandas

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/pandas-dev/pandas, licensed BSD-3-Clause, written in Python.

Evidence and recordings: https://argusic.com/subject/pandas

## Pinned environment

- Project commit: `63651d6717faa0fb850c2723c0183194255d6e1c`
- Test commit: `63651d6717faa0fb850c2723c0183194255d6e1c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 15.1 to 27.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 14 | 15.1 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/e98edd8e-df57-42f0-bb5d-c0781e0af861) |
| 2 | pass | 100 | 32 | 27.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/dc3b7c1a-e035-4175-ba3f-19a4bd074e7c) |
| 3 | pass | 100 | 25 | 25.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/8183f1c7-320c-4bab-b839-8e390946a6d1) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `externally-managed-environment blocked pip installs (PEP 668)`
- 0.5 min: `Could not find ninja version 1.8.2 or newer`
- 8 min: `Cython requires python3 dependency for link testing - missing Python.h and libpython3.12`
- 1 min: `fatal error: x86_64-linux-gnu/python3.12/pyconfig.h not found`
- 2 min: `cannot find -lpython3.12 / libpython3.12.a cannot make shared object`
- 0.5 min: `ZoneInfoNotFoundError 'No time zone found with key US/Pacific' (tzdata-legacy missing)`

Attempt 2:

- 8 min: `Missing python3.12-dev headers (Python.h, pyconfig.h) needed by Meson build system for Cython compilation`
- 2 min: `Cython sanity check failed because pyconfig.h includes a multiarch sub-path (x86_64-linux-gnu/python3.12/pyconfig.h) that wasn't on the include path`

Attempt 3:

- 20 min: `Missing Python dev headers (Python.h) and shared library (libpython3.12.so) , the system Python in this container is statically linked and stripped of all .so and dev files, preventing any Cython extension build`
- 2 min: `pandas/tests/indexes/datetimes/methods/test_tz_localize.py::TestTZLocalize::test_tz_localize_overflow_tzlocal failed , environment-specific timezone data issue (fails on this container but not a pandas bug)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
