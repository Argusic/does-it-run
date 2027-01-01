# mirage

**Verdict: runs.** Argusic Score 40 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/strukto-ai/mirage, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/mirage

## Pinned environment

- Project commit: `edf559fe79a9b723534495959dd59d9c47c4de37`
- Test commit: `edf559fe79a9b723534495959dd59d9c47c4de37`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 16.4 to 82.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 16.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/3a04ae6c-ae08-4143-ad77-6bbf674ac9ae) |
| 2 | fail | 20 | n/a | 30.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/1505ac2e-b784-43ad-aea6-0d24193ee9ae) |
| 3 | pass | 80 | 0.2 | 82.7 | 3 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/53776cf7-bc4c-4169-8645-b256d731dd63) |

## What was observed on a clean machine

Attempt 3:

- `test_diff_output.py: git error message ordering mismatch (--graph first vs --reverse first)`
- `test_find.py: file permission 664 vs expected 644 due to container umask`
- `test_bc.py: bc precision difference in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
