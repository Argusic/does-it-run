# treemd

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Epistates/treemd, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/treemd

## Pinned environment

- Project commit: `3147f2cca86fa143d7856276af86f4f663681538`
- Test commit: `3147f2cca86fa143d7856276af86f4f663681538`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 5.2 to 5.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 6 | 5.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/86ca7d1b-d731-4dbc-983e-498d659a1dd5) |
| 2 | pass | 100 | 3 | 5.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/7b9ac167-ed9c-45f2-8aa1-b1fe271c330c) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Test 'test_truecolor_detection_uses_env_vars' failed with NO_COLOR=1 set, causing detect() to return ColorMode::Mono which the assertion did not accept`

Attempt 2:

- 1 min: `test_truecolor_detection_uses_env_vars failed because NO_COLOR=1 is set in the container env, causing detect() to return Mono instead of Rgb/Indexed256`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
