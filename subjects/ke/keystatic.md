# keystatic

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Thinkmill/keystatic, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/keystatic

## Pinned environment

- Project commit: `c51af99a27adff9cb82633b788ea0f8c6fc18b6c`
- Test commit: `c51af99a27adff9cb82633b788ea0f8c6fc18b6c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 11.5 to 67.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 67.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/f53c75b7-39ad-431a-afc1-c4ad9b6dc3a9) |
| 2 | pass | 100 | 40 | 11.5 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/306966d7-015a-4c12-b74c-3dc70291eaa0) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js v18 doesn't support .mts files; needed v24`
- `13 snapshot mismatches in markdoc editor tests`
- `18 timeout failures across keystatic (27) and keystar/ui (4) projects (tests exceed 5000ms default)`

Attempt 2:

- 2 min: `pnpm not found - needed to install dependencies`
- 15 min: `Postinstall script fails on Node 18 - .mts file extension not recognized`
- 5 min: `rolldown linux-x64-gnu native binding missing (optional dependency not installed)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
