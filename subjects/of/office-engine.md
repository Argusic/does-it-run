# office-engine

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/p10node/office-engine, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/office-engine

## Pinned environment

- Project commit: `23a32a9465435a1ab538460af765c638f7aa0813`
- Test commit: `23a32a9465435a1ab538460af765c638f7aa0813`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 13.5 to 37.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.09 | 13.5 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/f79f470b-373c-418b-b074-bfffb018b0ee) |
| 2 | pass | 100 | 0.02 | 37.2 | 3 | 3 | standard | reviewed on 2026-12-30 | [run](https://argusic.com/run/ee93d074-7988-4c69-b024-507b6781c59a) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `npm run build fails because vite 8/rolldown requires Node >= 20.19.0 (installed is Node 18.19.1)`
- 1 min: `bun binary is not on PATH; bun installation via npm install is a musl binary that won't run on glibc`

Attempt 2:

- 0.3 min: `Bun not available (system has only Node.js v18)`
- 0.5 min: `bun run build failed because node_modules/.bin/vite uses system Node.js which lacks styleText export in node:util`
- 5 min: `3 mail.test.ts failures: RTF compress/decompress round-trip corrupted Unicode char 荤 (U+8364) via latin1() encoding`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
