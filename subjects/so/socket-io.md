# socket.io

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/socketio/socket.io, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/socket-io

## Pinned environment

- Project commit: `1eaa582d3b453e3e6f522300ed05b10da0a0799b`
- Test commit: `1eaa582d3b453e3e6f522300ed05b10da0a0799b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 8.9 to 30 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 29.1 | 30 | 9 | 9 | standard | not yet reviewed | [run](https://argusic.com/run/75349f8b-d94b-46b0-8cf1-6221689208e4) |
| 2 | pass | 100 | 3 | 8.9 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/d50c62ce-92da-4e9c-bc0b-7da4cc585940) |
| 3 | pass | 100 | 0.5 | 29.8 | 8 | 8 | standard | not yet reviewed | [run](https://argusic.com/run/1b76d560-a0d2-4bef-b9f7-1449f6f9b0be) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `npm ci failed: package-lock.json out of sync with package.json; missing puppeteer-core and chromium-bidi packages`
- 1 min: `npm install (with scripts) failed: @fails-components/webtransport-transport-http3-quiche build.js uses 'import with' syntax unsupported by Node 18`
- 1.5 min: `engine.io WebTransport tests fail: native QUIC module (webtransport.node) cannot be built on Node 18`
- 0.5 min: `engine.io-client WebTransport tests fail: same native module issue`
- 3 min: `engine.io-client test hooks failed: serialize-javascript@7.x uses bare 'crypto' global undefined in strict mode on Node 18`
- 1.5 min: `socket.io tests fail: uWebSockets.js native binary incompatible with Node 18`
- `@socket.io/cluster-engine redis tests fail: no Redis server available`
- `@socket.io/postgres-emitter tests fail: needs PostgreSQL server`
- `@socket.io/redis-streams-emitter no tests discovered: requires Redis server`

Attempt 2:

- 1 min: `npm ci failed: package-lock.json missing entries for puppeteer-core, chromium-bidi, and other WebDriverIO deps`
- `@fails-components/webtransport-transport-http3-quiche postinstall script fails on Node 18: import assertion syntax 'with { type: json }' not supported`
- `uWebSockets.js v20.56.0 does not support Node 18 (requires Node 20+)`
- `engine.io WebTransport test times out (needs native WebTransport module not available)`

Attempt 3:

- 0.5 min: `npm ci failed: lockfile out of sync (package-lock.json missing puppeteer-core, chromium-bidi, devtools-protocol, zod, webdriver-bidi-protocol)`
- 0.5 min: `npm install failed: @fails-components/webtransport-transport-http3-quiche install script uses import...with syntax (Node 20+)`
- 3 min: `uWebSockets.js native addon requires Node 20+, test suite fails on Node 18`
- 2 min: `engine.io-client test failure: mocha ESM import loses global crypto, serialize-javascript crashes`
- 2 min: `engine.io test/webtransport.mjs: @fails-components/webtransport-transport-http3-quiche native binary missing (no Node 20+ and no build tools)`
- 1 min: `engine.io-client test/webtransport.mjs: same native binary issue`
- `@socket.io/cluster-engine: 4 redis tests fail (no Redis server)`
- `@socket.io/postgres-emitter and @socket.io/redis-streams-emitter: require external Postgres/Redis`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
