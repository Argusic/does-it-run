# teacher-to-skills

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/JuneYaooo/teacher-to-skills, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/teacher-to-skills

## Pinned environment

- Project commit: `0ca966c83044d36eee1103861b7e7e64dd5787bf`
- Test commit: `0ca966c83044d36eee1103861b7e7e64dd5787bf`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 1.5 to 1.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 1.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/cf79a113-f48c-416a-8a12-4519cee3372c) |
| 2 | pass | 100 | 12 | 1.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/f2b35654-0c83-4b14-b338-068a7346c1e6) |

## What was observed on a clean machine

Attempt 2:

- 4 min: `rsync: command not found during install_as_skill.sh`
- 3 min: `pip install failed: externally-managed-environment`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
