# django-helpdesk

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/django-helpdesk/django-helpdesk, licensed BSD-3-Clause, written in Python.

Evidence and recordings: https://argusic.com/subject/django-helpdesk

## Pinned environment

- Project commit: `a3d61c598a728aa2a1c9043aac5dbfd3e91e10e2`
- Test commit: `a3d61c598a728aa2a1c9043aac5dbfd3e91e10e2`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.1 to 2.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 2.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/62f24388-f0a7-411b-8e23-4928e9a4f5ae) |
| 2 | pass | 100 | 3 | 2.4 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/029f0990-ceee-427f-b6fd-80b0d4b9ae31) |

## What was observed on a clean machine

Attempt 1:

- 0.25 min: `uv not installed in container`

Attempt 2:

- 1 min: `'uv' not found in environment`
- 1 min: `'yarn' not found in environment`
- 0.5 min: `yarn@1 refused to run due to packageManager: yarn@4.9.4 field in package.json`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
