# NearBeach

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/nearbeach/NearBeach, licensed MIT, written in CSS.

Evidence and recordings: https://argusic.com/subject/nearbeach

## Pinned environment

- Project commit: `dd051a04714a488953f170d2b366be88c522b5d1`
- Test commit: `dd051a04714a488953f170d2b366be88c522b5d1`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 13.7 to 16.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 6 | 16.5 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/365efc0c-ed79-4d6f-9620-3465eae06c72) |
| 2 | pass | 100 | 30 | 13.7 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/6fd83720-bfe7-415a-a0df-af1021c29587) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `pip externally-managed-environment`
- 2 min: `compression-webpack-plugin@12 needs crypto from Node 20`
- 2 min: `copy-webpack-plugin@14 uses toSorted() from Node 20`
- 3 min: `vitest@4 needs Node 20+`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
