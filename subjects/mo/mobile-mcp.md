# mobile-mcp

**Verdict: runs.** Argusic Score 94.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/mobile-next/mobile-mcp, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/mobile-mcp

## Pinned environment

- Project commit: `1025dd070fc934986dec9ea25458b0ab03bc54c7`
- Test commit: `1025dd070fc934986dec9ea25458b0ab03bc54c7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 2.1 to 9.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 1 | 2.5 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/16193f64-5a5d-4cb3-b5d8-175f18a82b51) |
| 2 | pass with mocks | 92 | 2 | 9.1 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/e150b6ee-6421-47cd-afb8-d76c041b287d) |
| 3 | pass | 100 | 2 | 2.1 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/4b4ed5c1-b11d-413b-b051-4ca89ebc581e) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js 18 installed, project requires >=20`

Attempt 2:

- 8 min: `Node.js 18 lacks globalThis.crypto in script-file mode (unlike eval mode). The MCP SDK uses bare 'crypto.randomUUID()' (index.cjs:565) and globalThis.crypto.subtle, which are undefined when running a .js file with Node 18, causing 'Referenc`
- 3 min: `@playwright/test@1.62.1 requires Node >=20 but only Node 18 is available`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
