# core

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/chaibuilder/core, licensed BSD-3-Clause, written in TypeScript.

Evidence and recordings: https://argusic.com/run/4a3f8131-39ad-45bf-9dd8-5e0a4beacce3

## Pinned environment

- Project commit: `56a002fec825020467fef0f6709cfc028c079b51`
- Test commit: `56a002fec825020467fef0f6709cfc028c079b51`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 7.1 to 11.9 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 15 | 11.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/4a3f8131-39ad-45bf-9dd8-5e0a4beacce3) |
| 2 | pass | 100 | 4 | 7.1 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/b1d48ed8-31fd-4c86-9808-0c12697b9eac) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `Node.js v18.19.1 installed but project requires >=22`
- 1 min: `pnpm not found (project uses pnpm@11.20.0)`
- 1 min: `Integration test migration folder missing (src/drizzle/migrations-sqlite/)`
- 1 min: `Integration tests fail with :memory: database in forked workers`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
