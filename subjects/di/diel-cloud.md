# diel-cloud

**Verdict: runs.** Argusic Score 93.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/aeonfun/diel-cloud, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/diel-cloud

## Pinned environment

- Project commit: `d57c8ac32603f70d722882edf7d1d2cd8710add0`
- Test commit: `d57c8ac32603f70d722882edf7d1d2cd8710add0`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.7 to 5.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 5.1 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/ece39dd5-199a-4e0d-81eb-928aba5fd95e) |
| 2 | pass | 86.67 | 5.2 | 2.7 | 3 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/0ac8f37f-c03b-48ce-81aa-9b4c5b38d9a1) |

## What was observed on a clean machine

Attempt 1:

- `Node.js 18.19.1 too old for Next.js 16 dashboard - dashboard build and typecheck fail with 'Node.js version >=20.9.0 is required'`
- 3 min: `webhook tests failed: worker.js uses ESM imports but package.json had no "type": "module"`
- 5 min: `webhook tests failed: Node 18 lacks global crypto in ESM loader realm used by register()`
- 3 min: `webhook tests failed: otel import cloudflare: protocol not resolvable in Node`
- 3 min: `Dashboard telegram-link tests failed 5 tests: crypto not defined in Node 18 tsx context`
- 2 min: `Dashboard npm test failed: Node 18 test runner doesn't support ** glob patterns`

Attempt 2:

- 1.5 min: `Node 18.19.1 missing global crypto.getRandomValues() - telegram-link.ts 5 tests failed`
- `Next.js 16 requires Node >=20.9.0 - build fails with Node 18.19.1`
- 0.5 min: `webhook tests require Cloudflare Workers runtime - import statements fail in plain Node 18`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
