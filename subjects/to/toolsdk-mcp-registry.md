# toolsdk-mcp-registry

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/toolsdk-ai/toolsdk-mcp-registry, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/toolsdk-mcp-registry

## Pinned environment

- Project commit: `09ad6e69a86d50f50250e86a3c16be1145841625`
- Test commit: `09ad6e69a86d50f50250e86a3c16be1145841625`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 3.9 to 7.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 8 | 7.2 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/35bb7627-6be4-4935-8bbe-33957f5b3d27) |
| 2 | pass | 100 | 5 | 3.9 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/d36f83e8-363a-4428-a78c-b4c41ebd9da2) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `System Node.js 18.19.1 is too old (project requires >=22)`
- 1 min: `pnpm, tsx, bun not installed`
- 1 min: `tsconfig target 'es2017' causes TS error on /s regex flag`
- 1 min: `Test failure: listTools assertion expects 1 arg but gets 2 (packageName, undefined)`

Attempt 2:

- `Node.js v18.19.1 below recommended v22.x; 155 packages want ^24.0.0, 1 wants ~22`
- `pnpm not pre-installed`
- 1 min: `TypeScript build failed: es2017 target lacks regex s flag (used in oauth-xss-escape.test.ts)`
- 1 min: `package-so.test.ts: listTools assertion expected 1 arg but code passes optional accessToken`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
