# taskgenius-plugin

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/taskgenius/taskgenius-plugin, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/taskgenius-plugin

## Pinned environment

- Project commit: `542809696e23a2c65ac4186ad13febc462c22944`
- Test commit: `542809696e23a2c65ac4186ad13febc462c22944`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.9 to 12.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 17 | 2.9 | 1 | 1 | standard | reviewed on 2026-12-24 | [run](https://argusic.com/run/a41a12c6-f3c8-4d83-a1d2-710d627745c2) |
| 2 | pass | 100 | 1 | 12.7 | 3 | 3 | standard | reviewed on 2026-12-24 | [run](https://argusic.com/run/cd8d59e4-7c5a-4df7-bb98-e1057f736dbf) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `tsc type-check fails: two incompatible obsidian versions in dependency tree (1.10.3 vs 1.16.0 via obsidian-daily-notes-interface). 12 type errors in src/dataflow/api/WriteAPI.ts and src/managers/habit-manager.ts`

Attempt 2:

- 1 min: `pnpm not found in PATH (required by packageManager field)`
- 6 min: `TypeScript build failure: obsidian@1.10.3 and obsidian-daily-notes-interface's transitive dep obsidian@1.16.0 created two incompatible copies of the obsidian types, causing TFile/Vault type mismatches (missing getConfig/appendBinary/Closeab`
- `SuggestPerformance test intermittently fails the 'efficiently generate suggestions' timing assertion (expect <1000ms) when all 188 suites run concurrently on a shared CPU`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
