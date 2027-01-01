# Chart.js

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/chartjs/Chart.js, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/chart-js

## Pinned environment

- Project commit: `7169e65147a47f3720957a6f156a33c838ab9f57`
- Test commit: `7169e65147a47f3720957a6f156a33c838ab9f57`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 5.4 to 21.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 21.5 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/36ceb506-497d-4ed5-a49a-b579885d9905) |
| 2 | pass with mocks | 92 | 6 | 7.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/c957597b-3ae2-49f4-a54c-5e043f915e1e) |
| 3 | pass | 100 | 5 | 5.4 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/ee385ddd-e629-491d-8a11-0568b2f94fa8) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `pnpm not pre-installed; npm install -g pnpm required`
- 3 min: `No Chrome/Firefox browsers installed on system`
- `1 test failure: pixel float tolerance (Expected 33.6 to be close to 31) due to Chromium 157 font rendering differences`

Attempt 2:

- 2 min: `Karma browser suite (pnpm test / pnpm test-ci) cannot run: it requires real Chrome and Firefox browsers, and none exist in this container (no root to install system packages; no Chrome/Firefox binaries, Puppeteer, or Playwright anywhere on`

Attempt 3:

- 1 min: `pnpm not installed - installed via npm -g to user prefix`
- 2 min: `No system browsers installed - added --no-sandbox to Chrome custom launcher flags and set CHROME_BIN env var to puppeteer-cached Chromium 112`
- `1 test flaky failure due to pixel precision diff in Chrome 112 font rendering (core.scale overrides should center labels when rotated in x axis)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
