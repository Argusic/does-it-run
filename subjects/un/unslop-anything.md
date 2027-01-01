# unslop-anything

**Verdict: runs.** Argusic Score 93.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/erkamyaman/unslop-anything, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/unslop-anything

## Pinned environment

- Project commit: `59542e4c3e3f177c815a2c85aa0f95cf3276e09f`
- Test commit: `59542e4c3e3f177c815a2c85aa0f95cf3276e09f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 12.5 to 26.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 80 | 0 | 22 | 3 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/52636c6d-0631-438f-adca-8c81ae1e4a15) |
| 2 | pass | 100 | 0 | 26.1 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/2beb3d24-89ca-499b-97a0-3497ee1bc057) |
| 3 | pass | 100 | 0 | 12.5 | 0 | 0 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/874f53eb-6606-49da-87ef-67b76ea6b36a) |

## What was observed on a clean machine

Attempt 1:

- `status-dot (js) stays fast on hostile input of 300020 characters: spawnSync ETIMEDOUT`
- `placeholder-content stays fast on a long line with many placeholder names (issue #1418): spawnSync timeout under load`
- `record reads native handlers, test tags and routes: hostile Dart closures CPU budget exceeded under load`

Attempt 2:

- 15 min: `Test 'status-dot (js) stays fast on hostile input of 300020 characters' timed out (>4000ms) due to catastrophic backtracking in the status-dot regex`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
