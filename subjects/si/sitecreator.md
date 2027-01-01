# SiteCreator

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/brunnojob/SiteCreator, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/sitecreator

## Pinned environment

- Project commit: `95afe743e7ee4fc39ffcfd6736a546418b7a6f25`
- Test commit: `95afe743e7ee4fc39ffcfd6736a546418b7a6f25`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 1.3 to 1.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 1.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/99b25164-b48e-4d51-ad3f-086fc0d19bc3) |
| 2 | pass | 100 | 8.2 | 1.3 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/fde26238-2d58-48be-ab46-b46d9bf03d09) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Test 'ZIP is readable by Python...' failed because it called 'spawnSync('python',...)' but the system has only 'python3'`

Attempt 2:

- 0.5 min: `ZIP test failed because it called 'python' which does not exist in this container (only 'python3' does)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
