# requests

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/psf/requests, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/run/f5b764b0-e8e9-4fbb-b3d9-5213a56a8bfe

## Pinned environment

- Project commit: `611c6162cbc4ac2020a2f91c7cfa4f3abf9bbb60`
- Test commit: `611c6162cbc4ac2020a2f91c7cfa4f3abf9bbb60`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 2.2 to 4.6 minutes
- Methodology: version 1.7, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 3.9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/f5b764b0-e8e9-4fbb-b3d9-5213a56a8bfe) |
| 2 | pass | 100 | 4.1 | 4.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/bd4563d6-bd90-436a-959d-f90ba49fbec0) |
| 3 | pass | 100 | 2 | 2.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/9404e3bf-3395-4612-828c-e583dacd853f) |

## What was observed on a clean machine

Attempt 1:

- 0.1 min: `python command not found - system only has python3`
- 0.2 min: `externally-managed-environment blocks system-wide pip install`

Attempt 3:

- 1 min: `Externally managed Python environment (PEP 668) prevented system-wide pip install`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
