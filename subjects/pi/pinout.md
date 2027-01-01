# pinout

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/j0ono0/pinout, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/pinout

## Pinned environment

- Project commit: `d46f4f1949b1360a07bc52a04c32f786975d702c`
- Test commit: `d46f4f1949b1360a07bc52a04c32f786975d702c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 11.9 to 34.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 34.7 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/0e04475b-56fc-477a-a238-d62884c2c452) |
| 2 | pass | 100 | 2.5 | 11.9 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/2392886f-3bc1-48cb-b9b0-878cffdccec9) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `CWD not restored on exception in export_diagram() caused cascade test failures`
- 3 min: `Floating-point precision differences between Python versions caused SVG content mismatches in tests`
- 1 min: `Windows backslash path separators in reference SVGs made them mismatch Linux-generated output`
- 1 min: `Missing Python packages: pandas, openpyxl, libsass needed by sample diagram scripts`

Attempt 2:

- 1 min: `Python venv required , system pip blocked by externally-managed-environment (PEP 668)`
- 2.5 min: `Missing extra dependencies needed by some sample/test modules: libsass, pandas, openpyxl`
- 1 min: `Floating-point rounding differences in attiny85 test (CPython 3.12 math vs older CPython)`
- 0.5 min: `os.path.relpath uses / on Linux vs \ on Windows , panel_layout tests compared forward vs backslash paths`
- 0.5 min: `Pandas int vs float formatting caused PCI-E test SVG mismatches (1 vs 1.0)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
