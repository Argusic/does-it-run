# android-ad-cleaner

**Verdict: runs.** Argusic Score 94.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/rddmwmddr/android-ad-cleaner, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/android-ad-cleaner

## Pinned environment

- Project commit: `90c267618b10d949f3052a510e90f4dc4ee0a803`
- Test commit: `90c267618b10d949f3052a510e90f4dc4ee0a803`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 2.3 to 5.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 5.1 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/37ce83ac-dc32-4e62-87e9-c883d78d7229) |
| 2 | pass with mocks | 92 | 2 | 2.3 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/d8957a37-155a-4f08-8583-91442501783f) |
| 3 | pass with mocks | 92 | 15 | 2.7 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/4fffd512-1ff4-443b-a2d3-edaedc0512d5) |

## What was observed on a clean machine

Attempt 1:

- 0.25 min: `No adb binary found; tool/run.py exits at import when adb is missing`
- 1.5 min: `pip refused system install: externally-managed-environment (PEP 668)`
- 1.5 min: `pywebview had no GUI toolkit (no gi, no qtpy, no Qt)`
- 2 min: `Qt xcb platform plugin failed: system libxcb-cursor0 missing; no root for apt`

Attempt 2:

- 1 min: `tool/run.py calls sys.exit() at import time when adb not on PATH, crashing all 9 test files that import it (test_regressions, test_community_1027, test_error_logs_1028, test_issue_regressions, test_k70_recipe, test_oneplus_recipe, test_rele`

Attempt 3:

- 5 min: `adb binary not found in container (required by run.py module-level import)`
- 2 min: `Externally-managed Python environment blocked pip install`
- 5 min: `GUI app.py required pywebview + Qt stack which were not listed in requirements.txt`
- `tool/explore.py crashes on --help or no args (IndexError on sys.argv)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
