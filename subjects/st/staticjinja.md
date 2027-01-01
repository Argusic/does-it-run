# staticjinja

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/staticjinja/staticjinja, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/staticjinja

## Pinned environment

- Project commit: `35350d093cf16edb128320371f3fc3a4b9f7ac60`
- Test commit: `35350d093cf16edb128320371f3fc3a4b9f7ac60`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 1.5 to 2.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.22 | 1.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/5e7de313-8300-4ee3-b1d7-52f9398f950a) |
| 2 | pass | 100 | 10 | 2.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/391594c5-3589-43e0-930a-f44c260a5800) |

## What was observed on a clean machine

Attempt 2:

- 5 min: `System has python3 but no python binary, breaking build.sh scripts`
- 3 min: `staticjinja entrypoint not in PATH (venv install)`
- 2 min: `test_entrypoints_no_args[command0] couldn't find bare staticjinja command`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
