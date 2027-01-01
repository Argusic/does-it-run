# OpenFactory

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/AgentlyLabs/OpenFactory, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/openfactory

## Pinned environment

- Project commit: `7c72919626e9ffcb15ae098cb9961fce3ff24545`
- Test commit: `7c72919626e9ffcb15ae098cb9961fce3ff24545`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 26.7 to 47.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0 | 47.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/2b9d44d0-2ed2-4b5a-b703-635daac7ce0a) |
| 2 | pass | 100 | 2.5 | 26.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/e98e5c64-5b44-41e7-8a3c-6b58daddfc47) |

## What was observed on a clean machine

Attempt 1:

- 25 min: `Flaky test 'of several held messages Enter sends the first, to the account that was chosen since' in test/first.test.mjs - calls() assertion raced with mock agent process startup`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
