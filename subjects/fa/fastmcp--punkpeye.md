# fastmcp

**Verdict: runs.** Argusic Score 92.9 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/punkpeye/fastmcp, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/run/46793793-3603-458f-a485-0801524f81f3

## Pinned environment

- Project commit: `915cc605988e1179ce2568d82443a3af77825f39`
- Test commit: `915cc605988e1179ce2568d82443a3af77825f39`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 26.3 to 56.9 minutes
- Methodology: version 1.9, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 52 | 56.9 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/46793793-3603-458f-a485-0801524f81f3) |
| 2 | pass with mocks | 78.67 | 1 | 53.4 | 3 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/9740cab6-6073-48b9-b32d-792488c48974) |
| 3 | pass | 100 | 26 | 26.3 | 4 | 4 | standard | reviewed on 2026-12-29 | [run](https://argusic.com/run/5456d479-52c2-4375-921b-59ad911f90a8) |

## What was observed on a clean machine

Attempt 1:

- 7 min: `36 edge transport tests fail: ReferenceError: crypto is not defined`
- 1 min: `pnpm install blocked by ERR_PNPM_IGNORED_BUILDS (esbuild, tldjs)`
- `openapi/loadSpec.test.ts and fromOpenAPI.offline.test.ts fail with ERR_REQUIRE_ESM`
- `SSE-dependent tests in FastMCP.test.ts, FastMCP.batch-methods.test.ts, FastMCP.ext-apps.test.ts, FastMCP.sse-auth.test.ts, FastMCP.oauth-no-store.test.ts, FastMCP.oauth-proxy.test.ts, FastMCP.oauth-body-reader.test.ts, FastMCP.routes.test.t`
- `CLI binary (dist/bin/fastmcp.js) requires Node 20+ (yargs-parser min version)`

Attempt 2:

- 5 min: `Node.js 18 does not support --experimental-eventsource flag required by vitest config, causing SSEClientTransport-based tests to hang`
- `4 tests time out in FastMCP.sse-auth.test.ts, FastMCP.routes.test.ts, FastMCP.oauth-proxy.test.ts, FastMCP.oauth-no-store.test.ts, FastMCP.batch-methods.test.ts, FastMCP.ext-apps.test.ts due to SSE/EventSource dependency requiring Node.js 2`
- `CLI binary fails on Node 18: yargs-parser requires Node.js 20+`

Attempt 3:

- 5 min: `Node.js v18.19.1 too old , 42 packages require ^22.14.0 || >=24.10.0`
- 2 min: `pnpm not installed globally`
- 1 min: `Build scripts blocked (esbuild, tldjs postinstall)`
- `CLI validate command cannot load .ts files directly`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
