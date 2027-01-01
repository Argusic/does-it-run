# gentle-shell

**Verdict: runs.** Argusic Score 98.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Gentleman-Programming/gentle-shell, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/gentle-shell

## Pinned environment

- Project commit: `b27bd328b95e83967ffc23f62b76e77901b91130`
- Test commit: `b27bd328b95e83967ffc23f62b76e77901b91130`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 29.2 to 43.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 42.2 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/c59f7a2c-0bb8-4fea-93c2-139fe94be9b2) |
| 2 | pass | 100 | 7 | 29.2 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/057eac01-ade6-45f2-a815-8a114eccf425) |
| 3 | pass | 96 | 43 | 43.2 | 5 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/86f4a48f-f3d5-444c-b0e7-69f9cf60e1c8) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js v18 is too old for pnpm 11 (needs >=22.13)`
- 1 min: `pnpm not globally installed`
- 30 min: `AbortSignal.timeout() in Node 22 emits process.exit which node:test treats as a process exit (cancelledByParent)`

Attempt 2:

- 2 min: `node 18.19.1 does not support --experimental-strip-types flag required by the project`
- 2 min: `pnpm not in default PATH in spawned child processes`
- 1 min: `@earendil-works/pi-ai dependency uses import attributes with {type:"json"} syntax requiring Node 20+`
- 1 min: `@earendil-works/pi-tui uses /v regex flag requiring Node 20+`

Attempt 3:

- 0.5 min: `pnpm not installed in container`
- 2 min: `Node.js v18 too old for @earendil-works/pi-coding-agent (needs enableCompileCache from node:module, added in Node 22)`
- 2 min: `check:provider-contract script missing --experimental-strip-types flag, cannot import .ts file`
- 10 min: `5 startup-banner unit tests fail with ERR_INVALID_TYPESCRIPT_SYNTAX when syncBuiltinESMExports() triggers TS stripper on JSON in Node 22.14.0`
- `36 tests cancelled (timeout) in full suite`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
