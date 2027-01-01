# content

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/nuxt/content, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/content

## Pinned environment

- Project commit: `75eff79a94b25a1e3f4f161efcbfc5d6b4ff3f5e`
- Test commit: `75eff79a94b25a1e3f4f161efcbfc5d6b4ff3f5e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 9.7 to 15.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2.5 | 9.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/d2eb6a8e-f0ca-4245-9289-3db4650f4a96) |
| 2 | pass | 100 | 3.5 | 15 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/7072a5ee-2261-434c-9278-a8a35a36facb) |
| 3 | pass | 100 | 15 | 15.5 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/ecb3724c-7cc0-4abb-b1b3-a8b19e7ad498) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `pnpm not in PATH; npm lacked permission to install globally`
- 1 min: `System Node.js v18 does not meet project requirement >=20.19.0`

Attempt 2:

- 1.5 min: `Node.js v18.19.1 too old (requires >=20.19.0); pnpm not found`
- 0.5 min: `npm install -g failed due to EACCES on /usr/local/lib/node_modules`
- `test/multi-collection-hmr.test.ts afterAll timed out at 10s under full suite`

Attempt 3:

- 2 min: `System Node.js v18.19.1 below required >=20.19.0`
- 1 min: `pnpm not installed; could not install globally (no root)`
- 3 min: `nuxt 4.5.2 rolldown peer dep resolved to 1.0.0-beta.57 missing ./utils export`
- `3 tests fail: node:sqlite unavailable in Node 20 (needs >=22.5)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
