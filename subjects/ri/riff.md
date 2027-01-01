# riff

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/rootscripts/riff, licensed AGPL-3.0, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/riff

## Pinned environment

- Project commit: `bd725edeb4686a37f307ddd3a75da1ebcb8b07d6`
- Test commit: `bd725edeb4686a37f307ddd3a75da1ebcb8b07d6`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 7.5 to 21.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 3 | 21.3 | 7 | 7 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/67d74cb8-403c-47b6-a0c5-793ea057751c) |
| 2 | pass | 100 | 0.4 | 7.5 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/4ef01fa8-a4a5-49f9-802b-1e500f2ecde4) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Missing root-level shim modules for test require() resolution (server, track-sort, lyrics-rtl)`
- 1 min: `stopServer() not defined or exported in server`
- 1 min: `tests read ../app.js but it only exists under src/renderer/`
- 1 min: `test vm.runInNewContext missed the second IIFE (fetch patching)`
- 1 min: `spotify auth test safeStorage mock missing getSelectedStorageBackend`
- 1 min: `require cache clearing didn't clear underlying server module state`
- 1 min: `track-sort module missing title-asc/artist-asc/duration-asc sort modes`

Attempt 2:

- 2 min: `Test 'renderer fetch sends the server token to Spotify account routes' failed: app.js at root was missing - test expected ../app.js from test/ dir to export fetch-patching IIFE`
- 2 min: `Test 'startServer resolves the real bound port (regression)' and other smoke tests failed: stopServer was not exported from server module`
- 1 min: `Tests ../lyrics-rtl.js and ../track-sort.js failed: modules not found at repo root level`
- 1 min: `Test 'Spotify login persists securely' failed: getSelectedStorageBackend is not a function on mock safeStorage object`
- 1 min: `Spotify-auth test failed after server restart: refreshed token count was 1 instead of 2 because the inner src/server/server.js module stayed in Node's require cache`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
