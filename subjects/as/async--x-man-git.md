# Async

**Verdict: runs.** Argusic Score 95 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/x-man-git/Async, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/run/9e27a61f-1467-45b6-aba7-f888414af618

## Pinned environment

- Project commit: `2c18a43c0711d1f991a6eabd913831f9c82794b0`
- Test commit: `2c18a43c0711d1f991a6eabd913831f9c82794b0`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 5.7 to 42.1 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 90 | 52 | 42.1 | 2 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/9e27a61f-1467-45b6-aba7-f888414af618) |
| 2 | pass | 100 | 2 | 5.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/4f03bb62-4c51-4d0c-a5aa-8b9bbe421741) |

## What was observed on a clean machine

Attempt 1:

- 15 min: `npm run build (chain) aborts: scripts/sync-builtin-team-repo.mjs exits 1 (source repo 'agency-agents' not present in container; only .md docs are synced from it)`
- `npm install exit path; npx first-check failed`

Attempt 2:

- `node v18.19.1 is below the project's >=20 requirement; npm install emitted 12 EBADENGINE warnings`
- `First Electron launch (without ASYNC_SHELL_LOAD_DIST) tried to connect to Vite dev server port 5173 (ERR_CONNECTION_REFUSED)`
- `GPU process crash in headless container renders window but process exits after ~13s`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
