# react-snap

**Verdict: runs.** Argusic Score 93.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/stereobooster/react-snap, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/react-snap

## Pinned environment

- Project commit: `e2746ebe63cc75a4943d076585fff5aa5b50751d`
- Test commit: `e2746ebe63cc75a4943d076585fff5aa5b50751d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 3.2 to 8.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 8.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/3d30fb6e-8310-4da2-ad70-6ddaafc229ee) |
| 2 | pass | 80 | 3.2 | 3.4 | 1 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/24bc8554-509a-483f-8e3c-4a81e94660f2) |
| 3 | pass | 100 | 0.3 | 3.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/295783c5-ec1f-40b7-99d1-213d2b06c3df) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `jest timeout in inlineCss - big file test: minimalcss took >5s on 140KB Bootstrap CSS`

Attempt 2:

- `No errors encountered`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
