# bookworm

**Verdict: runs.** Argusic Score 95.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/resarytrew/bookworm, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/bookworm

## Pinned environment

- Project commit: `2901dd461894bf610a0216900515b6f0d49dd71a`
- Test commit: `2901dd461894bf610a0216900515b6f0d49dd71a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4.5 to 6.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 6.3 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/ff509697-f272-40fa-be9f-8844c8bef85f) |
| 2 | pass | 91.43 | 0.6 | 4.5 | 7 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/d957b186-fb5f-4aa0-b41b-26d240df5a62) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js 18.19.1 cannot load TypeScript files natively (ERR_UNKNOWN_FILE_EXTENSION for .ts)`
- 1 min: `import ... with { type: 'json' } syntax requires Node.js 20+`
- 3 min: `global crypto not defined in ESM context with tsx --test runner on Node 18`
- 2 min: `Array.fromAsync not available in Node.js 18`
- 1 min: `Next.js 16 requires Node.js >=20.9 but only 18.19.1 available`

Attempt 2:

- 0.1 min: `JSON module import syntax 'import ... with { type: "json" }' not supported in Node.js 18`
- 0.1 min: `'crypto' global not available in Node.js 18 test runner worker threads`
- 0.1 min: `'Array.fromAsync' not available in Node.js 18`
- 0.1 min: `'crypto' bare global not available in Node.js 18 test runner; tsx needed for '.ts' imports`
- `Next.js 16 requires Node.js >=20.9.0; build and dev server cannot start on Node.js 18`
- `Playwright-based integration tests require Node.js >=20; cannot run on Node.js 18`
- `Firestore emulator tests (cloud.cts, offline-cloud.mjs) require external emulator`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
