# source-coppy

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/brunnojob/source-coppy, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/source-coppy

## Pinned environment

- Project commit: `a03989d3c898a1ac286020e7ffde413c9fd3ea6d`
- Test commit: `a03989d3c898a1ac286020e7ffde413c9fd3ea6d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.3 to 2.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 2.3 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/035808e5-cf34-4cdc-8b1b-8e05f42ff940) |
| 2 | pass | 100 | 12 | 2.9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/97a57894-47ba-493a-8d16-1f34d77f7ef5) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Test project.test.cjs spawns 'python' but only 'python3' is available in this container`

Attempt 2:

- 1 min: `JS test project.test.cjs calls spawnSync('python',...) but only python3 is available`
- 2 min: `Node.js v18 installed but project requires >=22; no root access to upgrade`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
