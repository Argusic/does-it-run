# spacers

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/actuallyakash/spacers, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/spacers

## Pinned environment

- Project commit: `f55b710d47e308674cab315084097684bba499cf`
- Test commit: `f55b710d47e308674cab315084097684bba499cf`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 3.2 to 10.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 10 | 10.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/363b8809-fb58-4569-8114-a1c836f68211) |
| 2 | pass with mocks | 92 | 0.1 | 3.2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/2fb8f48b-c1dc-4ffe-ad9d-063a21477e8e) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `npm had no test script (no existing test infrastructure)`
- 0.5 min: `Node.js v18.19.1 below jsdom v31's requirement of Node 20+`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
