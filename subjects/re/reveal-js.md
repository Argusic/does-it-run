# reveal.js

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/hakimel/reveal.js, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/reveal-js

## Pinned environment

- Project commit: `e240e175232fa2de660a02bc0d7bf5f655b159bb`
- Test commit: `e240e175232fa2de660a02bc0d7bf5f655b159bb`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 3.4 to 4.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 3.4 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/7c1eb47b-e5fa-447a-8077-287dd4295b03) |
| 2 | pass | 100 | 3 | 3.9 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/978648e4-ee83-4c0c-ae23-79b7e552cd26) |
| 3 | pass | 100 | 4.5 | 4.6 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/518c631d-0aa5-4717-b527-fb27c81aa811) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js v18.19.1 is below the required >=22.12.0`
- 2 min: `Puppeteer Chrome browser not found at expected cache path`
- 1 min: `Chrome crashpad_handler binary lacked execute permission`
- `Chrome requires --no-sandbox in container (no root)`
- 1 min: `No unzip utility available for extracting Chrome archive`

Attempt 2:

- 0.5 min: `npm install with Node v18 didn't install optional native binding @rolldown/binding-linux-x64-gnu, causing Vite build to fail`
- 0.5 min: `Puppeteer's bundled Chrome (v152) was not downloaded during initial npm install due to Node version mismatch`
- 0.2 min: `Chrome crashed with 'No usable sandbox' because test script adds --no-sandbox only when CI=true, which was not set`

Attempt 3:

- 1 min: `Node.js v18.19.1 too old (requires >=22.12.0)`
- 0.3 min: `Missing @rolldown/binding-linux-x64-gnu native addon`
- 0.5 min: `Rolldown 1.2.5 sourcemapPathTransform passes Array instead of string`
- 0.5 min: `Missing unzip binary for Puppeteer Chrome download extraction`
- 0.2 min: `Chrome sandbox not available in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
