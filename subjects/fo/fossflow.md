# FossFLOW

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Abrar74774/FossFLOW, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/fossflow

## Pinned environment

- Project commit: `0cccb06abdb73b5c30a74e9827d928842b190824`
- Test commit: `0cccb06abdb73b5c30a74e9827d928842b190824`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 5 to 18.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 18 | 18.3 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/fbe52773-621e-47d3-ae73-373dc12f8671) |
| 2 | pass | 100 | 5 | 5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/f077b41b-6e02-47a9-8113-713276aae578) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js version 18 < required >=24`
- 1 min: `test-diagram.json missing from e2e test copy path`
- 1 min: `test_node_placement.py driver fixture used webdriver.Remote instead of Chrome`

Attempt 2:

- 2 min: `Node.js v18.19.1 is below the minimum required version (>=24.0.0); Rspack requires Node.js 20.19+ or 22.12+`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
