# Leaflet

**Verdict: runs.** Argusic Score 83.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Leaflet/Leaflet, licensed BSD-2-Clause, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/leaflet

## Pinned environment

- Project commit: `125bda1e24d74d6f06f4075b0dab7ac10f3b5c10`
- Test commit: `125bda1e24d74d6f06f4075b0dab7ac10f3b5c10`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 2.5 to 5.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 2.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/0499de94-52d3-4e96-b420-c4792977db70) |
| 2 | pass | 100 | 2.5 | 3.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f10b2b76-de20-456b-b839-5aa438ce4053) |
| 3 | fail | 50 | 15 | 5.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/4f215385-6202-4b5d-8cd9-57228f03cd1f) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `System Node.js v18.19.1 did not meet min requirement for rollup/playwright/vitest`

Attempt 3:

- 2 min: `build/rollup-config.js uses import with {type:'json'} syntax unsupported in Node 18`
- 2 min: `serialize-javascript@7.0.5 needs crypto.getRandomValues, behind --experimental-global-webcrypto in Node 18`
- 5 min: `Test suite requires Vitest 5 (Node 22+) and Playwright (Node 20+); container has Node 18.19.1 with no root access`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
