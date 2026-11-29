# playwright

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/playwright-php/playwright, licensed MIT, written in PHP.

Evidence and recordings: https://argusic.com/subject/playwright

## Pinned environment

- Project commit: `8492788afdb920dcb04ec89bddeb3c4e93d3b5e2`
- Test commit: `8492788afdb920dcb04ec89bddeb3c4e93d3b5e2`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 17.1 to 17.1 minutes
- Methodology: version 1.4, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Run page |
|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 17.1 | 4 | 4 | [run](https://argusic.com/run/f6bc826b-cade-4ee1-bc44-655a2ca506b7) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `PHP 8.2+ not installed in container`
- 1 min: `Node.js 18 too old, project needs 20+`
- 1 min: `Missing PHP extensions dom, xml, zip (libzip.so.4)`
- 3 min: `Test PlaywrightTestCaseTrait and 5 functional test files used ExecutableFinder which finds system node v18`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
