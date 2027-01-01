# sendspin-bt-bridge

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/trudenboy/sendspin-bt-bridge, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/sendspin-bt-bridge

## Pinned environment

- Project commit: `38762b5ebbf0a295af8f5da6c2ccbbb07992b82d`
- Test commit: `38762b5ebbf0a295af8f5da6c2ccbbb07992b82d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 8.9 to 13.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 35 | 13.6 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/2dbf87c3-2309-474c-b755-75482199c346) |
| 2 | pass with mocks | 92 | 12 | 8.9 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/6250db79-2ab0-474b-ba81-c3ce14d093ce) |

## What was observed on a clean machine

Attempt 1:

- 12 min: `pycairo build fails: missing libcairo2-dev (no root) and no python3.pc for meson; PyGObject needs gi from system python3-gi apt package`
- 5 min: `ModuleNotFoundError: No module named gi at test collection (gst_support.py imports gi at module level)`

Attempt 2:

- `PyGObject (gi module) not installable in container , missing libcairo-dev and gobject-introspection system packages, cannot be pip-installed without root`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
