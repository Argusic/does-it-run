# developer-kit

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/giuseppe-trisciuoglio/developer-kit, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/developer-kit

## Pinned environment

- Project commit: `fe73fb33a09ee6562eeec7415a3f9a3bcf795177`
- Test commit: `fe73fb33a09ee6562eeec7415a3f9a3bcf795177`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3.6 to 3.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 4 | 3.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/aa4f73f3-f970-44ac-845d-0010d92989d9) |
| 2 | pass | 100 | 3 | 3.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/20093ec1-3fc9-41ac-aa8c-d747115a817d) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `SKILL.md missing required sections (## Overview, ## When to Use, ## Instructions, ## Examples)`

Attempt 2:

- 2 min: `make install failed with syntax error in install-*-if-exists targets: $(call warning ...) expanded inside shell if/then blocks causes bash syntax error`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
