# excalidraw-cli

**Verdict: runs.** Argusic Score 95 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/swiftlysingh/excalidraw-cli, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/excalidraw-cli

## Pinned environment

- Project commit: `838ff3caefc0511055db0780210a27ca704a1f0d`
- Test commit: `838ff3caefc0511055db0780210a27ca704a1f0d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3.5 to 7.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 90 | 7.6 | 7.6 | 2 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/e18d78d2-9ffe-4072-a8c4-7000823643a7) |
| 2 | pass | 100 | 2 | 3.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/a6a1f0b5-e1f9-40f2-bb06-d604f2fee960) |

## What was observed on a clean machine

Attempt 1:

- 2.5 min: `Node.js v18.19.1 is installed but project requires >=20.19.0`
- `Test 'is not behind any stable git tag' fails because the checkout has zero git tags`

Attempt 2:

- 2 min: `Node.js v18.19.1 in container is below the required >=20.19.0, causing jsdom's html-encoding-sniffer to crash with ERR_REQUIRE_ESM`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
