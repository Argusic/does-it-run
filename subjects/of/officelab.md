# officelab

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/dream-num/officelab, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/officelab

## Pinned environment

- Project commit: `e1281ad2ddd6961986559c0a1d0ee0aeb171f914`
- Test commit: `e1281ad2ddd6961986559c0a1d0ee0aeb171f914`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 2; wall time 1.1 to 54.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 1.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/ddee53c6-8858-4ab1-b432-a03fe4c41531) |
| 2 | pass | 100 | 0.5 | 54.8 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/f9ce8d7d-2743-43ec-b75e-8f15db31c8dc) |

## What was observed on a clean machine

Attempt 2:

- 35 min: `Node.js v18.19.1 (system) is too old; need >=22.13 for pnpm 11. Also Node 24.0.0's node:sqlite DatabaseSync has a bug: '?NNN' numbered parameters throw 'column index out of range', and null char '\u0000' in strings truncates the text on sto`
- 8 min: `MCP contract tests failed because dist/skill-data directory was missing (build artifact).`
- `Docker not available in the container, causing 3 verify-uvw tests to fail.`
- `display-name test checks Unicode version; expects 17.0 but Node 24.0.0 ships Unicode 16.0.`
- `One MCP behavior test is flaky (timing-dependent poll for rendererCapabilityCalls).`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
