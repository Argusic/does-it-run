# substance

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/substance/substance, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/substance

## Pinned environment

- Project commit: `d8dab972b8e06931f03a33b33a4e3fbd53cb2a7d`
- Test commit: `d8dab972b8e06931f03a33b33a4e3fbd53cb2a7d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.4 to 3.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1 | 3.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/a3e5a20f-2d37-428f-b916-542b6c1d4ba1) |
| 2 | pass | 100 | 0.32 | 2.4 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/ce6af999-d496-426a-85ff-dc2843f09882) |

## What was observed on a clean machine

Attempt 2:

- 0.1 min: `npm start fails: task 'dev' does not exist in make.js`
- 0.1 min: `node make vendor fails: could not resolve './css-select/index' from vendor/_css-select.js`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
