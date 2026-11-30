# next-devtools-mcp

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/vercel/next-devtools-mcp, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/next-devtools-mcp

## Pinned environment

- Project commit: `1b212fcfcdcbe258fde6a1111ae75a3d522692bf`
- Test commit: `1b212fcfcdcbe258fde6a1111ae75a3d522692bf`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 13.1 to 13.1 minutes
- Methodology: version 1.4, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Run page |
|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 14 | 13.1 | 3 | 3 | [run](https://argusic.com/run/0ab4db53-afcf-470f-acfa-ac9c0122f3e2) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js v18 lacks 'File' global needed by undici; tests crash immediately`
- 2 min: `pnpm not available on PATH (no root for global install)`
- 8 min: `ss command missing , pid-port and getPortsViaSs both return empty, process discovery finds PID but cannot resolve its port`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
