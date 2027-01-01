# deepsec

**Verdict: runs.** Argusic Score 98.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/vercel-labs/deepsec, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/deepsec

## Pinned environment

- Project commit: `ce646748b6b2d7b088107ac29944c4129c49f11d`
- Test commit: `ce646748b6b2d7b088107ac29944c4129c49f11d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 8.6 to 33 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 95 | 2.5 | 20 | 4 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/9d14343f-c7f1-4140-998a-1d9200924a82) |
| 2 | pass | 100 | 1 | 8.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/dde59937-f508-400e-b112-dd7f56a8b2d1) |
| 3 | pass | 100 | 31 | 33 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/ed12abc2-754b-4374-909c-782ff04c3896) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node v18 provided but project requires >=22`
- 0.5 min: `pnpm not found in PATH`
- 0.5 min: `Rollup native binary missing: install used --no-optional flag`
- 0.5 min: `packages/website build OOM-killed (1.9 GB RAM)`

Attempt 2:

- 5 min: `System Node.js is v18.19.1 but project requires >=22. 11 test files failed with 'SyntaxError: Invalid regular expression flags' under Node 18 due to regex features in a dependency only available in Node 22+.`

Attempt 3:

- 2 min: `Node.js v18 too old, required >=22`
- 15 min: `Shutdown handler tests flaky (~30% failure rate) due to tsx+Node22 race condition with process.listenerCount() during SIGINT dispatch, and write visibility races in overlay2 container filesystem`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
