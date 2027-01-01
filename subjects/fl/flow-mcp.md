# flow-mcp

**Verdict: runs.** Argusic Score 91 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/GTAI-1/flow-mcp, licensed ISC, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/flow-mcp

## Pinned environment

- Project commit: `d8bace39a2102fa171bcba3b36008f067ee4829b`
- Test commit: `d8bace39a2102fa171bcba3b36008f067ee4829b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 1.6 to 3.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 3 | 3.1 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/2233e8c1-598e-473a-b074-15a101e31457) |
| 2 | pass | 90 | 5 | 1.6 | 2 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/0434fdf2-15e6-4646-a7dd-19dd64e36be5) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js version 18 was installed, project requires >=22`
- 1 min: `Chrome not found in standard paths on Linux container`
- 1 min: `Chrome launch failed: CDP port never came up because --no-sandbox flag was missing for container environment`

Attempt 2:

- 2 min: `Node.js v18.19.1 bundled but project requires >=22`
- `Google Chrome not found in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
