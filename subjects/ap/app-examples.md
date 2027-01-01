# app-examples

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/miroapp/app-examples, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/app-examples

## Pinned environment

- Project commit: `e51fb9b06e02f4cf02fe258fef49ef3be1d85038`
- Test commit: `e51fb9b06e02f4cf02fe258fef49ef3be1d85038`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 6.8 to 7.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 1 | 7.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/fd16dd60-3699-4ecb-aeae-c49baf52aeeb) |
| 2 | pass with mocks | 92 | 20 | 6.8 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/aa2361a1-e710-4d17-af55-083fd5151e3e) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `yarn command not found in container`
- 1 min: `Python pip fails with externally-managed-environment`
- 1 min: `node-passport-oauth hardcodes empty clientID/clientSecret`

Attempt 2:

- 5 min: `Hardcoded Miro API URLs in examples/node-oauth/index.js prevent use with mock servers`
- 5 min: `Hardcoded Miro API URLs in examples/python-flask-starter-with-oauth/app.py prevent use with mock servers`
- 3 min: `Missing .env files in both node-oauth and python-flask-starter-with-oauth examples`
- 5 min: `Python pip install blocked by PEP 668 externally-managed-environment`
- 2 min: `Root workspace npm install fails due to missing husky dependency for prepare script`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
