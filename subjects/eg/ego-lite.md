# ego-lite

**Verdict: runs with mocks.** Argusic Score 87.6 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/citrolabs/ego-lite, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/ego-lite

## Pinned environment

- Project commit: `dca7003349c5f7132189ba00547cbbd7ff8e597e`
- Test commit: `dca7003349c5f7132189ba00547cbbd7ff8e597e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 3; wall time 1.7 to 4.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 4.3 | 1.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/94bd6d02-bd91-4c58-b225-2d1e947e6372) |
| 2 | pass with mocks | 92 | 2.3 | 1.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/e0f718d8-47a2-4451-a589-85bbe177488d) |
| 3 | pass with mocks | 78.67 | 0.1 | 4.3 | 3 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/334eb1e0-b40f-4c75-92df-4c166d12f96f) |

## What was observed on a clean machine

Attempt 1:

- 1.5 min: `Node.js v18 installed, project requires >=22`

Attempt 2:

- 2.3 min: `Node.js v18 installed, project requires >=22`

Attempt 3:

- 1 min: `Node v18.19.1 is below the package's Node >=22 requirement; npm ci warned EBADENGINE and npm test failed with "Could not find '/work/repo/package/ego-browser/src/**/*.test.mjs'."`
- 1 min: `npm run e2e reported "Ego Lite CLI not found at ego-browser" and every browser case failed.`
- 0.1 min: `The skill install script failed with "error: this script only supports macOS", exit 1.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
