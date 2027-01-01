# axonhub

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/looplj/axonhub, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/axonhub

## Pinned environment

- Project commit: `809470775720976864a299f6d7d44cf464ccaa18`
- Test commit: `809470775720976864a299f6d7d44cf464ccaa18`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 11.5 to 87.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | timeout | none | n/a | 87 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f3d51907-19b3-462c-a98b-dfd07a2124f3) |
| 2 | timeout | none | n/a | 87.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/9c15fbb1-9ffe-4ce3-8317-a34707bf8eb2) |
| 3 | pass | 100 | 11 | 11.5 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/d16fe681-14d4-4fd0-87f1-013b9183c0a4) |

## What was observed on a clean machine

Attempt 3:

- 1 min: `Go not installed (require go 1.26.0)`
- `pnpm not installed`
- 1 min: `Node.js v18 too old for Vite 7`
- `Frontend build out of memory`
- 1 min: `@tailwindcss/oxide native binding not found after Node 18 install`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
