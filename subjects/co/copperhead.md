# copperhead

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/copperheadhq/copperhead, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/copperhead

## Pinned environment

- Project commit: `e26be947ed31a35fbbb52623174bb25017d6cd44`
- Test commit: `e26be947ed31a35fbbb52623174bb25017d6cd44`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 31 to 38.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 68 | 31 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/de27ee7b-fed0-46e5-a7a8-7e070e61460d) |
| 2 | pass with mocks | 92 | 4 | 38.2 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/5d25a56e-a33e-4ed4-bc06-03bf3f531120) |

## What was observed on a clean machine

Attempt 1:

- `Node.js v18.19.1 installed but project requires ≥20. Install and typecheck/build succeed with engine warnings.`
- `kicad-cli binary not on PATH. Created mock kicad-cli at /home/runner/bin/kicad-cli that handles version, ERC/DRC reporting, netlist export, load probing, and fab export by returning well-formed empty results.`
- `5 test files / 4 tests fail because they require real KiCad stock footprint libraries and real ERC analysis: board-populate (suite crash, 44 skipped), create-layout-draft (suite crash, all skipped), create-footprints (1 test), draft-ir-bom`

Attempt 2:

- 1 min: `Node.js v18.19.1 is too old (project requires >= 20)`
- 2 min: `kicad-cli not found on PATH , KiCad is not installed in the container`
- `7 tests still fail because mock kicad-cli cannot detect real ERC violations, validate s-expression syntax, or cross-check footprints (all require real KiCad)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
