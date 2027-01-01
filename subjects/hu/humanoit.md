# humanoit

**Verdict: runs with mocks.** Argusic Score 49 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/azakhary/humanoit, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/humanoit

## Pinned environment

- Project commit: `7c9c8984a696cb7cc65d9bc0a5bf421b79cc6da4`
- Test commit: `7c9c8984a696cb7cc65d9bc0a5bf421b79cc6da4`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 3; wall time 1.1 to 13.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 35 | 7 | 13.5 | 4 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/3873877a-92ab-4ba7-8536-cff9e6e01bda) |
| 2 | pass with mocks | 92 | 9.5 | 9.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/79f999f8-8913-4823-a4c4-9ca9cbd8a9a4) |
| 3 | fail | 20 | n/a | 1.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/cf9da918-bccd-4a90-aa2e-822c5504a3d8) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Node.js v18.19.1 is too old; project requires 22.12+`
- `npm run dev requires HUMANOIT_PREVIEW_HOME with PrivateAssets/CharacterRuntime, PrivateAssets/Materials, PrivateAssets/Library , proprietary Epic Games character data that cannot be bundled, mocked (SHA-256 pinned in pack-files.json), or do`
- `31 tests in the full suite (npm test) fail at module load because they transitively import src/epic/tables.js which calls loadTables() requiring ~/Humanoit/PrivateAssets/Epic/Tables/* with exact-size and exact-SHA-256 files from the Epic Ga`
- `test:packages and test:export need Chromium/Chrome (browser E2E) , not installed and cannot be installed without root`

Attempt 2:

- 1.5 min: `System Node.js v18.19.1 is too old , Vite 7 requires Node >=20.19.0 and several test imports use 'import with {type:'json'}' syntax (Node >=20) and 'registerHooks' from node:module (Node >=22.15)`
- 1 min: `The public test script lists tests/hair-studio/alembic-export.test.mjs which imports a .ts file directly (alembicExport.ts) , Node can't load TypeScript natively`
- 0.5 min: `Vite dev server refuses to start without HUMANOIT_HOME or HUMANOIT_PREVIEW_HOME pointing to a prepared private asset directory with character data, which the project requires`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
