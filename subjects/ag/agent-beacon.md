# agent-beacon

**Verdict: runs.** Argusic Score 94.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Asymptote-Labs/agent-beacon, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/agent-beacon

## Pinned environment

- Project commit: `7e47847cf18fc9383af19e20d624bbcd6bc3bd3d`
- Test commit: `7e47847cf18fc9383af19e20d624bbcd6bc3bd3d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 6.4 to 10.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 8 | 9.1 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/6c236b5c-63f6-4f83-8161-69039bc7f15f) |
| 2 | pass | 100 | 28 | 10.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/a4181b9c-d475-4f96-9845-faa3db2f0a0a) |
| 3 | pass with mocks | 92 | 25 | 6.4 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/d9bf63f8-57ba-4cfd-9525-6c221195f2bb) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Go 1.24+ not installed on system`
- 1 min: `Node.js v18 too old for browser-extension (needs >=22)`
- 1 min: `bun not installed and installer requires unzip (not available)`

Attempt 3:

- 5 min: `Go compiler not found - project requires Go 1.24+`
- 1 min: `sqlite3 CLI not installed - macOS test-endpoint-scripts.sh Fleet SQL check fails`
- 2 min: `Node.js v18.19.1 too old - packages/asymptote-sdk-js needs >=20, browser-extension needs >=22`
- 1 min: `bun not installed - required for plugins/* tests`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
