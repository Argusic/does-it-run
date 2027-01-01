# fastify-http-proxy

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/fastify/fastify-http-proxy, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/fastify-http-proxy

## Pinned environment

- Project commit: `1ef4b3c66647f7bc3c93ac67c6946971308e0553`
- Test commit: `1ef4b3c66647f7bc3c93ac67c6946971308e0553`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3.6 to 15.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 3.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/410ed392-a00f-4dd9-8595-fdad51984491) |
| 2 | pass | 100 | 0.24 | 15.1 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/f66b1cbd-4eb2-4b55-be11-7e1e2a73d617) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `npm test's lint step crashed on system Node v18.19.1: ERR_REQUIRE_ESM requiring ESM find-up/index.js from neostandard (needs Node >=20)`
- 1 min: `examples/example.js calls reply.redirect(302, 'https://fastify.dev') with wrong argument order, so its /upstream/redirect route returns FST_ERR_BAD_STATUS_CODE 500; the origin produces the same 500 on its own`

Attempt 2:

- 0.2 min: `Node.js v18 missing global File required by undici 7.x`
- 0.5 min: `t.plan() and t.assert.* not available in Node.js 20 TestContext`
- 0.3 min: `Backslash normalization in validateDestination() treated %5C as path separator breaking tests`
- 0.3 min: `reply-from rejects decoded backslash for HTTP but not WS - percent-encoded backslash tests need split expectations`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
