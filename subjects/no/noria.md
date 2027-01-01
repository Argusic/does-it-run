# Noria

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/AhmadHassan-BTed/Noria, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/noria

## Pinned environment

- Project commit: `68a46c1e4402566ab5e54433d7d5e0aaba2d522a`
- Test commit: `68a46c1e4402566ab5e54433d7d5e0aaba2d522a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 2.6 to 11.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 10 | 11.3 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/5cb59b46-b7cb-4560-81fd-b96b23e58f81) |
| 2 | pass | 100 | 2.5 | 2.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/d84b4841-d468-4701-89d2-79abe7b79223) |
| 3 | pass | 100 | 1.2 | 2.6 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/8f1d8a72-6f30-453d-84c8-31d03bf2c3e8) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `npm install failed: puppeteer postinstall tried to download Chrome but unzip is missing from the container (required by @puppeteer/browsers extraction)`
- 2 min: `pip3 install -r requirements.txt failed: externally-managed-environment (PEP 668) prevents system-wide pip install on Ubuntu 24.04`

Attempt 2:

- 0.5 min: `puppeteer failed to download chrome v149.0.7827.22 during npm install , no browser available in container`
- 0.2 min: `pip install failed with externally-managed-environment error (PEP 668)`

Attempt 3:

- 0.3 min: `Puppeteer Chrome download failed - cannot install browser binaries without root or network cache`
- `Node.js v18.19.1 is below the required >=22.12.0, causing EBADENGINE warnings for puppeteer/chromium-bidi`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
