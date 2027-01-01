# ply2d

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/danielwh2/ply2d, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/ply2d

## Pinned environment

- Project commit: `d375859b6950fd9b33c91dbf69a991bbf1e4a784`
- Test commit: `d375859b6950fd9b33c91dbf69a991bbf1e4a784`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 2.1 to 4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 2.1 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/f61549c1-f503-4903-aa80-a1e08aa23c48) |
| 2 | pass | 100 | 3 | 4 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/c1293eca-3813-460d-8d2f-3c06b19b2d34) |
| 3 | pass | 100 | 3 | 2.8 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/602824e2-00e1-4fb9-a5e4-46fb1078cd3a) |

## What was observed on a clean machine

Attempt 1:

- 0.1 min: `npm install failed: Cannot read properties of null (reading 'edgesOut') , npm 9.2.0 can't resolve modern peer deps`
- 0.5 min: `npm run build failed: import.meta.dirname is undefined in Node 18`
- 1 min: `npm test failed: rolldown (vitest 4.x dep) uses node:util styleText (Node 20+)`
- 0.5 min: `pip3 install pillow numpy failed: externally-managed-environment`

Attempt 2:

- 2 min: `npm install fails with 'TypeError: Cannot read properties of null (reading 'edgesOut')' due to npm 9 on Node 18 with modern peer dependency resolution`
- 1 min: `'scripts/postbuild.mjs' uses 'import.meta.dirname' which is only available in Node 21+`
- 1 min: `'npm test' fails: rolldown cannot find native binding '@rolldown/binding-linux-x64-gnu' (optional dependency not pulled)`
- 1 min: `'npm run test:py' fails because pillow and numpy are only available via system pip which rejects with PEP 668`

Attempt 3:

- 1 min: `System Node.js v18.19.1 is below the required Node >=20. npm install failed with arborist error.`
- 1 min: `Python test (check.py) failed because numpy is not installed.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
