# otel-desktop-viewer

**Verdict: runs.** Argusic Score 96.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/CtrlSpice/otel-desktop-viewer, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/otel-desktop-viewer

## Pinned environment

- Project commit: `58f5624af37b0e3ddbe08e909a94f7b626c7fda2`
- Test commit: `58f5624af37b0e3ddbe08e909a94f7b626c7fda2`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 26.8 to 51.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 26.8 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/b468e3b2-f308-45f5-af23-eb7e9c562b04) |
| 2 | pass | 93.33 | 11 | 51.1 | 6 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/eaaa3776-8185-445d-93c8-34877643a703) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Go 1.26 not installed in container (required)`
- 2 min: `Node 26 not installed (required, .nvmrc specifies 26)`
- `TestStoreMemoryCapAndSwitchPreservation failed: DuckDB Out of Memory error due to max_temp_directory_size limit in constrained environment`
- `TestScopedSearchStaysWithinMemoryCapOnHighCardinalityDatapoints failed: DuckDB Out of Memory error`
- `TestMigration030EvalsScaleCappedMemoryUpgradeAndReadBench failed: DuckDB Out of Memory error`

Attempt 2:

- 3 min: `Go 1.26 not installed in container`
- 2 min: `Node.js 18 does not meet dependency requirement (needs ^22.12.0) and Playwright needs Node >=20`
- `3 Go store tests fail with DuckDB Out-of-Memory errors: TestStoreMemoryCapAndSwitchPreservation, TestScopedSearchStaysWithinMemoryCapOnHighCardinalityDatapoints, TestMigration030EvalsScaleCappedMemoryUpgradeAndReadBench`
- `TestHomeAttributeMatchesSQL in store/queries fails because Node 22 does not natively support .ts file imports (requires Node 26 --experimental-strip-types or Node 26+)`
- `Install-clean Makefile target failed on Playwright due to Node 18; needed Node 22`
- `Build requires NODE_OPTIONS=--experimental-strip-types for .ts scripts; Makefile's build-ts runs node scripts/check-lockfile.ts directly`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
