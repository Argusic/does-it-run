# claudeblattman

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/chrisblattman/claudeblattman, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/claudeblattman

## Pinned environment

- Project commit: `12e14d42d5c8af6383019ac27ef91e898e812fc2`
- Test commit: `12e14d42d5c8af6383019ac27ef91e898e812fc2`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 1.7 to 1.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 6 | 1.7 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/1ed276ed-6208-478d-9382-b3f25ef02839) |
| 2 | pass | 100 | 3 | 1.7 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/bb555cd5-bb58-4844-b8ac-dd721d91f2c2) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `Python pip install blocked by externally-managed-environment on Debian`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
