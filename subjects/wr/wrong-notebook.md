# wrong-notebook

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/margrop/wrong-notebook, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/wrong-notebook

## Pinned environment

- Project commit: `0424666f5066238c1fc5b8908f20f65dbe47f574`
- Test commit: `0424666f5066238c1fc5b8908f20f65dbe47f574`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 7.5 to 33.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 6 | 7.5 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/109129e3-06d5-4d39-9c1a-7d4f9392e801) |
| 2 | pass | 100 | 33 | 33.2 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/9794799c-7131-4a74-8b23-f771b7fc7a24) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js v18 is too old (requires Node.js 22+)`
- 1 min: `rolldown native binding @rolldown/binding-linux-x64-gnu missing (npm ci only installs optional deps for current platform)`
- 2 min: `node:sqlite built-in module not available in Node.js 22.11.0 (database-migrations test requires >=22.12.0)`

Attempt 2:

- 3 min: `Node.js v18 in container but project requires v22+`
- 5 min: `vitest 5.0.5 hangs with default forks pool when running >10 test files`
- `npm warns EBADENGINE for jsdom and undici (require Node >=22.22.2)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
