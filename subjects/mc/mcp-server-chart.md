# mcp-server-chart

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/antvis/mcp-server-chart, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/mcp-server-chart

## Pinned environment

- Project commit: `e2a8fb7c185e17c75c067817ff1a2acfddf49aa1`
- Test commit: `e2a8fb7c185e17c75c067817ff1a2acfddf49aa1`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 13.1 to 44.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 37 | 37.8 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/3c481f48-dc51-45c8-a930-efe75b0d5a46) |
| 2 | pass | 100 | 47 | 44.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/6093a4b2-6c7b-4443-a06e-35df63f6c04f) |
| 3 | pass with mocks | 92 | 13 | 13.1 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/8051fd44-02c1-4b82-b828-d5e0b08775e9) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `spreadsheet.json test fixture mismatch: Zod v4 serializes union as type array instead of anyOf`
- 10 min: `ReferenceError: crypto is not defined in Node 18 CJS when MCP SDK calls crypto.randomUUID()`
- `SSE multi-client test failed with 404 (cascade from streamable crash leaving port occupied)`

Attempt 2:

- 47 min: `npm run build emitted a 43-test suite that failed (39/43) out of the box in this container (Node 18.19.1): SDK 1.32.x streamable transport threw ReferenceError: crypto is not defined, and zod 4.6.7's union-to-JSON-Schema compaction broke th`
- 20 min: `SSE with multiple clients failed reliably when run after the streamable test (SSE error Non-200 status code 404) because the crashing streamable server held port 1122`

Attempt 3:

- 3 min: `Zod v4 schema serialization differences: 27 chart JSON fixtures had mismatched property ordering and union type representations`
- 5 min: `Streamable HTTP transport fails with 'crypto is not defined' on Node 18 due to @hono/node-server@2.2.0 incompatibility (requires Node >=22.12.0)`
- 3 min: `Server tests timed out trying to reach external API at antv-studio.alipay.com`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
