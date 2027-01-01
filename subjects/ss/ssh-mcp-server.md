# ssh-mcp-server

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/classfang/ssh-mcp-server, licensed ISC, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/ssh-mcp-server

## Pinned environment

- Project commit: `eb9416819823ebe627c42ad5b06352e22bf3c615`
- Test commit: `eb9416819823ebe627c42ad5b06352e22bf3c615`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 6.1 to 10 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 7 | 6.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/1dcb64da-7800-465d-b651-a0d801c31cf8) |
| 2 | pass | 100 | 0.1 | 10 | 1 | 1 | standard | reviewed on 2026-12-29 | [run](https://argusic.com/run/53285da1-d91f-46e9-9da2-6bf0fc5fad2b) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Node.js v18.19.1 too old (requires >=20); SDK uses crypto bare global undefined in Node 18 ESM`

Attempt 2:

- 9 min: `The @modelcontextprotocol/server SDK 2.6.0 uses bare identifier 'crypto' which is not defined as a global in Node.js 18 ESM modules (ReferenceError at WebStandardStreamableHTTPServerTransport.handlePostRequest line 626, crypto.randomUUID())`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
