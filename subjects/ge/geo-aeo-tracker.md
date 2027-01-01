# geo-aeo-tracker

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/danishashko/geo-aeo-tracker, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/geo-aeo-tracker

## Pinned environment

- Project commit: `949c51687b108e4aee538f9634152c99c4b9ab08`
- Test commit: `949c51687b108e4aee538f9634152c99c4b9ab08`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3.9 to 4.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 4.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/3ad7ab8f-55f2-473d-a8b0-e4bc2693a86f) |
| 2 | pass | 100 | 17 | 3.9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/3c4a4a15-91fa-4dc3-a4d0-6ee36021bf1f) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js 18 is too old; Next.js 16 requires >=20.9.0`

Attempt 2:

- 5 min: `Node.js v18.19.1 too old for Next.js 16 (requires >=20.9.0); npm install warned about unsupported engines and next build refused to run`
- 2 min: `Stale node_modules_old/ directory from backup caused TypeScript errors referencing @babel/core/gensync module`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
