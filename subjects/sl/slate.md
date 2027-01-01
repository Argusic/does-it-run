# slate

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ianstormtaylor/slate, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/slate

## Pinned environment

- Project commit: `0f847cb9b059debdfd125dd62e967cb3b3ca3a62`
- Test commit: `0f847cb9b059debdfd125dd62e967cb3b3ca3a62`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 4.5 to 9.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1 | 4.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/a4de3bd8-36aa-47ad-b444-76add99719ae) |
| 2 | pass | 100 | 0.5 | 4.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/669335a6-8cce-465f-ad53-5dc5d6b0cacb) |
| 3 | pass | 100 | 0.45 | 9.3 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/c0963b4c-03a8-4089-a617-92c11203a64e) |

## What was observed on a clean machine

Attempt 3:

- 0.2 min: `Global yarn was unavailable ('yarn: not found') and Corepack was absent.`
- 0.2 min: `'yarn playwright install chromium' was routed to the 'playwright test' package script and returned 'Error: No tests found'.`
- 2.5 min: `The Chromium suite launched 43 parallel workers against the combined 'yarn start' watcher/dev server; the watcher exited 129 and retries failed with 'ERR_CONNECTION_REFUSED'.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
