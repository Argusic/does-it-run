# got

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/sindresorhus/got, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/got

## Pinned environment

- Project commit: `e1d87d2ced01d5b7d855a7dc8b091bf7b014a1e4`
- Test commit: `e1d87d2ced01d5b7d855a7dc8b091bf7b014a1e4`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 35.8 to 60.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 60.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/b81ddc23-d633-4778-8274-2d9c79a4ef76) |
| 2 | pass | 100 | 25 | 44.9 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/adf403e3-e62a-413f-9941-be0d463652d8) |
| 3 | pass | 100 | 37 | 35.8 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/70172365-1ea1-4275-b7d4-7f064a7b21ca) |

## What was observed on a clean machine

Attempt 2:

- 5 min: `System Node.js v18 does not satisfy engine requirement >=22`
- 5 min: `Initial Node.js v22.0.0 too old for dnsOrder 'ipv6first' and ALPN callback APIs`
- 5 min: `Test server binds to 0.0.0.0; direct connection fails with EADDRNOTAVAIL in Docker container`
- 5 min: `1 pre-existing test failure in test/timings.ts - 'cached DNS lookups reuse resolved addresses in timing requests'`
- 1 min: `npm install warnings about unsupported engines (node versions) for several devDependencies`

Attempt 3:

- 2 min: `Node.js v18.19.1 pre-installed but project requires >=22. Downloaded Node.js v22.11.0 binary.`
- 10 min: `2 ALPNCallback tests in test/https.ts fail on Node.js 22: ERR_TLS_ALPN_CALLBACK_WITH_PROTOCOLS`
- `Node.js v22.11.0 SIGABRT crash (has_pointer_data assertion) causes 1 unhandled rejection in https tests`
- `2 flaky test failures in test/timings.ts from port exhaustion when running parallel tests`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
