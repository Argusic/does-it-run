# agentsafe

**Verdict: runs.** Argusic Score 90 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/decionis/agentsafe, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/agentsafe

## Pinned environment

- Project commit: `fb309cacb00a4b818bd425020b7f1815c8b76cfd`
- Test commit: `fb309cacb00a4b818bd425020b7f1815c8b76cfd`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4.4 to 6.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 6.1 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/f27b4803-c122-4a16-9514-c43ed8ca0248) |
| 2 | pass | 80 | 5 | 4.4 | 1 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/7c3d5ae6-dfc4-42e0-b6ae-949afe36f0af) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js 18.19.1 on PATH but project requires >=22.14.0`
- 0.1 min: `pnpm not available on PATH`
- 0.5 min: `Go not available for govern contract tests (Go binary under /work/repo/govern/cmd)`

Attempt 2:

- `govern contract tests fail: need loopback Decionis server (ENOENT)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
