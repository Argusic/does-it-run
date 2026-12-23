# anti-slop

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/dmmulroy/anti-slop, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/run/ccb75d1a-803f-48c2-a5ae-4a56d0ac30f1

## Pinned environment

- Project commit: `c44ef22ca116d0ba62a3ff663a0bd13a3f3fa40b`
- Test commit: `c44ef22ca116d0ba62a3ff663a0bd13a3f3fa40b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 3.6 to 12.5 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 10 | 12.5 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/ccb75d1a-803f-48c2-a5ae-4a56d0ac30f1) |
| 2 | pass | 100 | 4 | 3.6 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/6635ae50-facc-4a2a-8c2f-099f9d5e9f71) |
| 3 | pass | 100 | 0 | 4.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/0a7ea6f8-ba99-471d-bf2c-b5b284cae4ba) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `pnpm not found in container`
- 0.2 min: `oxlint native binding @oxlint/binding-linux-x64-gnu missing (optional dependency not installed by default)`
- 3 min: `Node.js 18 lacks import.meta.dirname support and cannot load .ts plugin files`

Attempt 2:

- 1 min: `pnpm not found in container`
- 1 min: `oxlint native binding missing: pnpm skips optional deps by default so @oxlint/binding-linux-x64-gnu was never installed`
- 2 min: `Node.js 18.19.1 too old: oxlint 1.78.0 uses import.meta.dirname (requires Node 21.2+) and its binding requires Node >=20.19.0`
- 1 min: `Node.js 22.0.0 cannot load .ts files as JS plugins (TypeError: Unknown file extension .ts)`

Attempt 3:

- 5 min: `Container has Node.js 18.19.1 but oxlint v1.78.0 requires ^20.19.0 || >=22.12.0. The native binding @oxlint/binding-linux-x64-gnu was not fetched by pnpm due to the engine mismatch, and oxlint/dist/plugins-dev.js uses import.meta.dirname (a`
- 3 min: `The CLI test (require-readable-spacing-cli.test.ts) spawns 'pnpm exec oxlint' with a .ts plugin specifier, but Node cannot load .ts files without a TypeScript loader, so the binary failed with ERR_UNKNOWN_FILE_EXTENSION.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
