# utazora

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/utazora/utazora, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/utazora

## Pinned environment

- Project commit: `06f2fb60ff027d1b843c409569dd91c3200e8ee7`
- Test commit: `06f2fb60ff027d1b843c409569dd91c3200e8ee7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 16.5 to 18.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 9 | 18.4 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/4e07c1d9-adb8-4f13-b0b4-5fd2d94ab76d) |
| 2 | pass | 100 | 15 | 16.5 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/91562a16-3876-44ee-8cb5-b77bc8112f7c) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js v18 too old (needs >=22.13.0)`
- 5 min: `FTS5 not available in Node.js built-in SQLite , LIKE fallback used phrase matching instead of per-token, failing multi-word punctuation-heavy queries`
- 1 min: `e2e test hardcoded healthJson.fts === true assertion`

Attempt 2:

- 2 min: `System Node.js v18.19.1 too old (requires >=22.13.0)`
- 8 min: `Official Node.js SQLite build lacks FTS5 (fts5 module not compiled in)`
- `Some tests (accounts, runners) hang when run concurrently with others`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
