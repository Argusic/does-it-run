# proxy

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/RelayPlane/proxy, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/proxy

## Pinned environment

- Project commit: `bdceda091cbc3e021febd68cf42cf548cecc227d`
- Test commit: `bdceda091cbc3e021febd68cf42cf548cecc227d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 18.6 to 33.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 20 | 18.6 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/8aef700c-ff06-4a81-abd8-3c77b5710d6b) |
| 2 | pass | 100 | 3 | 33.8 | 7 | 7 | standard | not yet reviewed | [run](https://argusic.com/run/25351eee-5321-4f4c-ad04-844dab8cd276) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `nanoid v5 is ESM-only but @relayplane/core and other packages use require('nanoid') (CJS)`
- 2 min: `vitest.config.ts alias points to ../learning-engine/src/index.ts which doesn't exist`
- 3 min: `Missing 'default' export in @relayplane/* package.json exports`
- 2 min: `crypto global not available in Node 18 (crypto.randomUUID used in background-detector.test.ts)`
- 1 min: `tsx binary not in .bin directory (launcher.test.ts)`

Attempt 2:

- 5 min: `Nested @relayplane/* packages depend on nanoid v5 which is ESM-only, but packages are CommonJS compiled, causing ERR_REQUIRE_ESM at runtime`
- 2 min: `vitest config alias for @relayplane/learning-engine pointed to non-existent ../learning-engine/src/index.ts path`
- 1 min: `background-detector.test.ts uses crypto.randomUUID() without importing crypto`
- 3 min: `ci-workflow-config.test.ts and plans-config tests use path.join(__dirname, ../../..) which resolves to / (filesystem root) in standalone repo`
- 1 min: `launcher.test.ts requires tsx binary not installed`
- 1 min: `relayplane-readme-truth-pass test expected README pitch string that differs from actual README`
- `9 test files (58 tests) fail due to missing monorepo-only files: /apps/marketing-site/ pages, /mcp-server/ source, and dashboard React components`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
