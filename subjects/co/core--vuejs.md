# core

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/vuejs/core, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/run/04f7133f-ac38-43ee-b80a-e938f6fdb440

## Pinned environment

- Project commit: `4ab865a848a1da3d10fb674f857e5fff13094644`
- Test commit: `4ab865a848a1da3d10fb674f857e5fff13094644`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 3.5 to 16.7 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 15 | 6.4 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/04f7133f-ac38-43ee-b80a-e938f6fdb440) |
| 2 | pass | 100 | 4.5 | 16.7 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/685bf2a2-24da-478c-86b0-b0c0cd8cd68d) |
| 3 | pass | 100 | 1.5 | 3.5 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/612b87fa-3448-4c2d-b90c-02baba1b3cf3) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Node.js v18 is too old; Vue 3.5.43 requires >=20.0.0 and rolldown native binding requires ^20.19.0||>=22.12.0`
- 2 min: `pnpm not found after node switch; had to install it via npm with a custom prefix`
- 2 min: `Rolldown native binding @rolldown/binding-linux-x64-gnu was not fetched by pnpm due to engine version mismatch during initial install`

Attempt 2:

- 0.5 min: `Node.js 18.19.1 included in container is below the project's minimum of v20.0.0`
- 1 min: `pnpm was not available in the container`
- `puppeteer postinstall failed to download Chrome (no unzip available and no root)`
- 0.5 min: `undici@8.9.0 calls webidl.util.markAsUncloneable which doesn't exist in Node.js 20, causing jsdom to fail and all 11 thread worker errors`
- `rollup not found on PATH during build script because node_modules/.bin isn't in the shell PATH`

Attempt 3:

- 0.3 min: `Node.js 18 installed but project requires >=20`
- 0.1 min: `pnpm 9.2.0 installed but project uses pnpm@12.4.2`
- `Timing-sensitive test: computed performance test failed with 37ms > 30ms threshold`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
