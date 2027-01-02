# svelte

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/sveltejs/svelte, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/svelte

## Pinned environment

- Project commit: `1ead99a38e67055c944c0eef58c4d2a7d51223e3`
- Test commit: `1ead99a38e67055c944c0eef58c4d2a7d51223e3`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 15.4 to 15.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 15 | 15.4 | 2 | 2 | standard | reviewed on 2027-01-01 | [run](https://argusic.com/run/4d2cce8d-bf0c-4d65-a125-d610414952ce) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `pnpm build failed: Node.js 18 can't run .ts build scripts directly (ERR_UNKNOWN_FILE_EXTENSION)`
- 10 min: `pnpm test failed: 10 failures , Array.prototype.toReversed missing in Node 18, Playwright requires Node 20+, URL search params reactivity differences in Node 18`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
