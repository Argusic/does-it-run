# dinotty

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/xichan96/dinotty, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/dinotty

## Pinned environment

- Project commit: `1f9ca05b199d44734c7c1a2dc9840939ae259819`
- Test commit: `1f9ca05b199d44734c7c1a2dc9840939ae259819`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 2; wall time 12.4 to 13.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 13.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/7499f418-5dfd-48d7-b7a5-4a522f0d066f) |
| 2 | pass | 100 | 7 | 12.4 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/2457a9c9-b5e8-4f27-a9c6-bd535e4b14d3) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `crypto.hash is not a function (Node 18 compat with @vitejs/plugin-vue 6.x)`
- 2 min: `JavaScript heap out of memory during vite build`
- 2 min: `workspace search test fails with empty path (rg "" fails)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
