# obsidian-local-rest-api

**Verdict: runs.** Argusic Score 91.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/coddingtonbear/obsidian-local-rest-api, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/obsidian-local-rest-api

## Pinned environment

- Project commit: `0278df908a9112d3e694f94c02f196f101dc095a`
- Test commit: `0278df908a9112d3e694f94c02f196f101dc095a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 2.1 to 16.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 82 | 2 | 16.8 | 2 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/1674d3ba-95f4-44fd-b3bd-2c004b8efb84) |
| 2 | pass with mocks | 92 | 8 | 2.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/83513ca3-5536-4110-885f-fe42e6980560) |
| 3 | pass | 100 | 0.5 | 5.4 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/1112feb1-55a7-46cb-98c0-1ce01de98e73) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `6 certificates tests failed: SSL routines::ee key too small (RSA 1024-bit keys rejected by OpenSSL 3.0 on Node 18)`
- 2 min: `mcpSessionfulClient test fails: pkce-challenge requires ESM VM API unsupported by Node 18 (project requires >=22)`

Attempt 2:

- 7 min: `Node.js v18 installed but project requires >=22`

Attempt 3:

- 1 min: `Node 18 installed but project requires >=22`
- 1 min: `certificates.test.ts: TEST_KEY_SIZE=1024 caused OpenSSL 3 ee key too small`
- 1 min: `certificates.test.ts: time-dependent failure after key size fix (leaf within renewal window)`
- 2 min: `mcpSessionfulClient.test.ts: pkce-challenge uses import() unsupported by Jest VM`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
