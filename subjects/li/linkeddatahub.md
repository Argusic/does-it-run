# LinkedDataHub

**Verdict: runs.** Argusic Score 93.5 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/AtomGraph/LinkedDataHub, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/linkeddatahub

## Pinned environment

- Project commit: `558c1b9e8482838b878955e04539fd9f37ccd2f9`
- Test commit: `558c1b9e8482838b878955e04539fd9f37ccd2f9`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 4.5 to 7.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 87 | 7 | 7.1 | 4 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/79ebf512-b97b-4101-98d4-4cd24c7f6cf3) |
| 2 | pass | 100 | 4.5 | 4.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/e99e5cc6-6d5c-4f6f-a3b5-328a56e49adf) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `No Java runtime found in container`
- 0.5 min: `No Maven build tool found in container`
- `No Docker available in container (cannot run Docker Compose stack)`
- 1 min: `JS test failure: rows.toReversed is not a function in Node.js 18`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
