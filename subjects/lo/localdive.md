# localdive

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/EschatiaLabs/localdive, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/localdive

## Pinned environment

- Project commit: `ea2f41893c49f2ced197ec52b5943fc3b2ceaaf5`
- Test commit: `ea2f41893c49f2ced197ec52b5943fc3b2ceaaf5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 5.2 to 5.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 22 | 5.2 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/e7bdd15a-46ed-432d-87c9-49fb5dd5f258) |
| 2 | pass | 100 | 22 | 5.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/9e265461-50a6-4a55-95fe-45372901a7dc) |

## What was observed on a clean machine

Attempt 1:

- 8 min: `evdev C extension build failed because Python.h was not found (no python3-dev system package)`
- 1 min: `3 test collection errors: ModuleNotFoundError for PySide6 (optional GUI dependency)`
- 2 min: `uv not pre-installed in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
