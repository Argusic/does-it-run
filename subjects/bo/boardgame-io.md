# boardgame.io

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/boardgameio/boardgame.io, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/boardgame-io

## Pinned environment

- Project commit: `5e9a2c94bde803fae8b081958c406c4d0a7be8ae`
- Test commit: `5e9a2c94bde803fae8b081958c406c4d0a7be8ae`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 2.8 to 12.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1.5 | 2.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/27560d4a-0f98-4730-8b5e-792ce853a90b) |
| 2 | pass | 100 | 3 | 5.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/12981e13-d28d-4ded-a406-d89f0d2e921a) |
| 3 | pass | 100 | 25 | 12.7 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/58249a2e-9d16-4c50-8f6a-16fd07fb232a) |

## What was observed on a clean machine

Attempt 3:

- 1 min: `pnpm not available (Node 18 lacks corepack)`
- 3 min: `rollup.config.js uses ESM import/export, not supported by Node 18 without type:module`
- 5 min: `crypto.getRandomValues not available in Node 18 worker threads (used by @rollup/plugin-terser via serialize-javascript)`
- 1 min: `globalThis.crypto not available in jsdom test environment on Node 18`
- 1 min: `Array.prototype.toReversed not available in Node 18 (used by @koa/router 15.7+)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
