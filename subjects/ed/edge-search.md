# edge-search

**Verdict: runs.** Argusic Score 93.5 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/renruyi/edge-search, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/edge-search

## Pinned environment

- Project commit: `303decedf78132b02f730c8b9b84dac78628d543`
- Test commit: `303decedf78132b02f730c8b9b84dac78628d543`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 26.5 to 32 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 26 | 26.5 | 8 | 8 | standard | not yet reviewed | [run](https://argusic.com/run/87273394-a522-480e-b461-2b9d130162b3) |
| 2 | pass | 95 | 24 | 32 | 4 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/37d4e6eb-fb0c-4f34-b008-a9aef8e0138d) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js v18.19.1 below minimum >=20 requirement`
- 2 min: `pnpm package manager not available`
- 1 min: `rolldown native binding missing (optional dependency not installed by pnpm)`
- `vitest requires Node >=20 for rolldown bundler`
- 1 min: `node:sqlite not available in Node 18`
- 8 min: `Node.js built-in sqlite lacks FTS5 module (needed for full-text search)`
- 3 min: `better-sqlite3 v13.2.0 segfaults on Node 22.12 (NAPI_VERSION 10 vs runtime max 9)`
- 5 min: `14 test files and 2 bench files import from node:sqlite directly`

Attempt 2:

- 20 min: `CompressionStream('deflate-raw') not supported in Node 18 - caused 90+ test failures in backend-segments`
- 2 min: `vitest 4.x requires node:util.styleText (Node 21+) - test runner couldn't start`
- 1 min: `eslint 10.x uses util.styleText (Node 21+) - lint crashed`
- `14 test suites import DatabaseSync from node:sqlite (Node 22+ built-in) - not available in Node 18`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
