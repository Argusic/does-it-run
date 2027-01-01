# life-kline

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/miounet11/life-kline, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/life-kline

## Pinned environment

- Project commit: `7abf184df370452ee8279d72c8b45bc09e19913b`
- Test commit: `7abf184df370452ee8279d72c8b45bc09e19913b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3.5 to 7.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 7 | 7.4 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/75a19bc2-fa20-40f9-a774-18dd6c39aa40) |
| 2 | pass | 100 | 2 | 3.5 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/1072fe05-c06c-4a79-b3fc-d5e8392c6232) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `npm install failed with ERESOLVE peer dependency conflict on react-helmet-async with React 19`
- 2 min: `createUserProfile in database.js: 16 SQL placeholders for 15 columns`

Attempt 2:

- 1 min: `npm install failed with ERESOLVE dependency conflict: react-helmet-async@2.0.5 requires react@^16.6.0||^17.0.0||^18.0.0 but project uses react@^19.0.0`
- `better-sqlite3@12.5.0 requires Node 20.x+ but Node v18.19.1 is installed`
- `SMTP server at smtp.example.com is unreachable (placeholder in .env.example)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
