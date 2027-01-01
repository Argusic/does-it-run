# yantr

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/besoeasy/yantr, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/yantr

## Pinned environment

- Project commit: `5846a25369675ac9850e74aa0cfa761ab6f98249`
- Test commit: `5846a25369675ac9850e74aa0cfa761ab6f98249`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3.5 to 4.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 6 | 4.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/c58ab47b-aca8-4c40-a01e-e2df12793353) |
| 2 | pass | 100 | 3.2 | 3.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/cfe5cea1-258e-4ace-8148-2b77279eba34) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `Go binary not found in container , needed for core backend build and tests`
- 2 min: `NODE_OPTIONS=--experimental-global-webcrypto required for nostr-tools tests (Node 18 lacks globalThis.crypto for @noble/hashes)`
- `vitest couldn't resolve .vue files in router tests because Node environment lacked @vitejs/plugin-vue`

Attempt 2:

- 1.5 min: `UI tests failed on 8 nostr tests due to Node 18 missing crypto.getRandomValues in vitest worker context`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
