# awesome-muse-connectors

**Verdict: runs with mocks.** Argusic Score 46 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Anil-matcha/awesome-muse-connectors, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/awesome-muse-connectors

## Pinned environment

- Project commit: `34d1378bac88e9cdd51a1400af6249692d6586f6`
- Test commit: `34d1378bac88e9cdd51a1400af6249692d6586f6`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 2; wall time 0.6 to 6.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.5 | 6.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/16ae7163-a8ae-4db5-87ff-035ba6034894) |
| 2 | fail | 0 | 0 | 0.6 | 1 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/b7641f1d-539c-43f0-9477-846917d5e328) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Missing Muse runtime dependency (dynamic_credentials module at /opt/hatch/skills/skill-creator/bin/)`

Attempt 2:

- 3 min: `This repository is a documentation catalog of connector SKILL.md files and workflow templates for Meta Muse , it has no installable software, no build/packaging files, no test suite, and no executable application to run.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
