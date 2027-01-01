# ClickStack

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ClickHouse/ClickStack, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/clickstack

## Pinned environment

- Project commit: `0262822da3bb638dc5fc8cbb2105ced6ba0c25ce`
- Test commit: `0262822da3bb638dc5fc8cbb2105ced6ba0c25ce`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 15.6 to 29.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 2.5 | 15.6 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/49e9395b-bc9c-414b-a214-3d7ae9752c99) |
| 2 | pass | 100 | 27 | 27.5 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/bfee310a-14f9-46fd-bc84-b55313d628ce) |
| 3 | pass | 100 | 8 | 29.9 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/385e5a4f-0dae-4f80-93ba-ff3f5bfe4864) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Default Node.js v18.19.1 doesn't support Array.prototype.toSorted() used in packages/app/src/components/DBSearchPageFilters.tsx`
- `Docker not available in container - cannot start ClickHouse, MongoDB, or OTel collector for integration/E2E tests`

Attempt 2:

- 3 min: `Node.js v18.19.1 is too old - no corepack, yarn not installed. Yarn 4.13.0 had to be downloaded as a standalone binary from yarnpkg.com`
- `No Docker available - cannot run docker compose for ClickHouse, MongoDB, or full dev stack`
- 2 min: `yarn lint:fix hangs when run without a TTY (doesn't output progress)`
- 1 min: `packages/cli: 4 test suites (tileRender, termchart, adhocChart, sourcemaps) fail because chalk v5 is ESM-only and Jest is configured for CJS`
- 10 min: `packages/app: 10 suites fail (5379 pass, 77 fail) due to worker OOM for large test files and 3 timeout issues in UserPreferencesModal test`

Attempt 3:

- 5 min: `Node.js v18 available but project requires >=22.16.0`
- 1 min: `yarn binary not found on PATH`
- `Docker not available in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
