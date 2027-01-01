# mcp-server-cloudflare

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/cloudflare/mcp-server-cloudflare, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/mcp-server-cloudflare

## Pinned environment

- Project commit: `1d7a16b25db74ed44539cd5079e2db46b42f08db`
- Test commit: `1d7a16b25db74ed44539cd5079e2db46b42f08db`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 6.5 to 7.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 6.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/2afce454-776c-4dd8-bd17-4030c0ebabbe) |
| 2 | pass | 100 | 12 | 7.5 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/95be7076-44a3-4e5f-b7c7-93c212259a84) |
| 3 | pass | 100 | 6 | 6.8 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/444f76e7-0550-424a-add2-588f73c4dbaf) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Node 18 lacks global File API required by undici/workerd`

Attempt 2:

- 1 min: `pnpm not found in PATH (missing Node.js package manager)`
- 5 min: `ReferenceError: File is not defined from undici (vitest 4 requires Node >= 20)`

Attempt 3:

- 1 min: `Node.js v18.19.1 too old - missing global File constructor required by @cloudflare/vitest-pool-workers`
- 1 min: `pnpm not installed in environment, needed by the monorepo`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
