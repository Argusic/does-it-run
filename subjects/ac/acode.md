# Acode

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Acode-Foundation/Acode, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/acode

## Pinned environment

- Project commit: `b7dbe3d69dcf5165e19581fe3927f0838dce09f4`
- Test commit: `b7dbe3d69dcf5165e19581fe3927f0838dce09f4`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 6.5 to 19.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 13.6 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/f12291ec-ba07-4e6f-9bd1-af099631ebd1) |
| 2 | pass | 100 | 20 | 19.4 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/7b8c1609-ae39-46d3-b952-2aae6b48eb1c) |
| 3 | pass | 100 | 8 | 6.5 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/7b936dce-6052-45af-a5dc-53a8d0dc1415) |

## What was observed on a clean machine

Attempt 1:

- 4 min: `codemirror-lsp-client submodule was empty; npm install failed because its prepare script (cm-buildhelper) ran before its own devDependencies were installed`
- 5 min: `Node 18 lacks node:util.styleText used by vitest v4/rolldown`
- 1 min: `npm install with Node 22 hit arborist bug on package-lock.json from Node 18`
- 1 min: `6 tests in lspMultiClient.test.js failed: multiple instances of @codemirror/state loaded, breaking instanceof checks`
- 1 min: `immersiveFullscreenPrepare.test.js timed out after 5s formatting a 23KB Java file with prettier-plugin-java`
- `cordova build/android launch failed (no JDK/Android SDK)`

Attempt 2:

- 2 min: `Submodule codemirror-lsp-client not checked out (empty directory)`
- 2 min: `@babel/core v8 is ESM-only and uses Node 20+ syntax ('with'), failing on Node 18.19.1`
- 2 min: `vitest v4.1.11 requires Node >=20; 'node:util' export 'styleText' missing on Node 18`
- 3 min: `vitest 1.x missing 'toHaveBeenCalledExactlyOnceWith' matcher`
- 2 min: `Node 18 lacks global 'crypto' in happy-dom environment, causing ReferenceError in adRewards tests`
- 1 min: `vitest 1.x actionStack async timer test timing was fragile`

Attempt 3:

- 1 min: `npm install failed: codemirror-lsp-client submodule prepare script required @codemirror/buildhelper which wasn't installed yet`
- 1 min: `npm install failed: @babel/core@8 uses 'import ... with { type: 'json' }' syntax not supported by Node 18`
- 1 min: `vitest@4.1.11 requires Node 20+ (uses 'styleText' from 'node:util' not in Node 18)`
- 2 min: `9 test files failed: 7 with SyntaxError from babel v8 'with' imports, 2 with 'crypto is not defined' in happy-dom environment`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
