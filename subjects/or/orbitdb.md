# orbitdb

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/orbitdb/orbitdb, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/orbitdb

## Pinned environment

- Project commit: `2ee8387240dc0220266d170eac608a2d54de709e`
- Test commit: `2ee8387240dc0220266d170eac608a2d54de709e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 2.1 to 7.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 4.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/57861821-8422-4bb1-ae75-5279595966ef) |
| 2 | pass | 100 | 6 | 2.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/a77a740f-0396-47a3-b117-0e1709cb9e05) |
| 3 | pass | 100 | 33 | 7.8 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/48fd103e-8d49-4399-accc-408cdcdc8adf) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js v18.19.1 below required >=22.0.0`

Attempt 3:

- 1 min: `ReferenceError: File is not defined (undici@7.x requires Node 20+)`
- 1 min: `ReferenceError: CustomEvent is not defined (libp2p peer-store)`
- 1 min: `TypeError: Promise.withResolvers is not a function (it-queue/mortice)`
- 2 min: `Error: crypto.getRandomValues must be defined (@noble/hashes via @libp2p/crypto)`
- 1 min: `Error: WebSocket is not defined (@libp2p/websockets transport)`
- 1 min: `Missing node options in mocha config prevented npm test from working out of the box`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
