# hexo

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/hexojs/hexo, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/hexo

## Pinned environment

- Project commit: `751e856691bfe24182cf8763feb29db0422dcfee`
- Test commit: `751e856691bfe24182cf8763feb29db0422dcfee`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 5.3 to 35.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1 | 18.2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/71e2b51f-4fbd-4500-adaa-f3600681f770) |
| 2 | pass | 100 | 33 | 35.1 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/0425c463-48e3-4a03-91f2-b2246208b59f) |
| 3 | pass | 100 | 4 | 5.3 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/c610397f-873b-4b73-a6f8-ffe5d3854f72) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `Node v18.19.1 pre-installed, project requires >=20.19.0`
- 1 min: `4 test failures in test/scripts/processors/asset.ts (page - type: create-exist, update, delete, delete-not-exist)`

Attempt 2:

- 10 min: `Node 18.19.1 in container is below engines (node >=20.19.0); npm test crashed with ERR_UNKNOWN_FILE_EXTENSION on .ts and ERR_REQUIRE_ESM on tildify/nanoid`
- 12 min: `4 tests in test/scripts/processors/asset.ts failed (ANSI color assertion, cuid id mismatch, delete tests) on first run`
- 3 min: `hexo server process exited when its exec session ended (no listener on port)`

Attempt 3:

- 3 min: `Node.js 18.19.1 is below the required >=20.19.0 , npm install emitted EBADENGINE warnings but succeeded`
- 1 min: `mocha v10 uses dynamic import() for .ts files which fails on Node 18 , ERR_UNKNOWN_FILE_EXTENSION`
- 1 min: `NO_COLOR=1 env var causes 4 asset processor tests to fail on ANSI color assertions`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
