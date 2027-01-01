# mcp-pointer

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/etsd-tech/mcp-pointer, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/mcp-pointer

## Pinned environment

- Project commit: `59601d17ed63176e994f82d20558c386272cad4f`
- Test commit: `59601d17ed63176e994f82d20558c386272cad4f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.3 to 2.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1 | 2.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/ffc863db-b9ae-4871-bd6e-bbedbf2a8599) |
| 2 | pass | 100 | 6 | 2.3 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/4a56b7f1-7d1a-4e74-8140-8fbb33369696) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `pnpm not found in PATH`
- 1 min: `npm install -g pnpm failed (EACCES)`
- 2 min: `esbuild and unrs-resolver build scripts blocked by pnpm`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
