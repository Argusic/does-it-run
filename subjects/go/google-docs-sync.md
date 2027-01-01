# google-docs-sync

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/cedricdelpoux/google-docs-sync, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/google-docs-sync

## Pinned environment

- Project commit: `efe722c0f663f1b33a8d6ec70e350ec3637de73d`
- Test commit: `efe722c0f663f1b33a8d6ec70e350ec3637de73d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 3.2 to 3.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 3.2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/38f010ee-2678-4e8b-a386-bf79efdf4a17) |
| 2 | pass with mocks | 92 | 1.2 | 3.4 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/d7c9d105-39c1-4b08-9b76-25645a8f70e6) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js 18 on system path, but project requires >=22.12`
- 1 min: `Missing @rolldown/binding-linux-x64-gnu optional dependency (npm did not install it during npm install)`

Attempt 2:

- 0.5 min: `Node.js v18.19.1 does not meet project requirement >=22.12`
- 0.3 min: `Missing @rolldown/binding-linux-x64-gnu optional dependency from initial npm install with wrong Node version`
- 0.1 min: `google-oauth2-env-vars test uses --test-coverage-exclude flag not available in Node 18`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
