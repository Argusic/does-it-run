# bludit

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/bludit/bludit, licensed MIT, written in PHP.

Evidence and recordings: https://argusic.com/subject/bludit

## Pinned environment

- Project commit: `074773eff34b91c002ab9d99029a3edca4934bf1`
- Test commit: `074773eff34b91c002ab9d99029a3edca4934bf1`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 5 to 9.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 4 | 9.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/1184dc42-0b1f-4a40-b7d9-e231df658047) |
| 2 | pass | 100 | 5 | 5 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/1cde1357-62d4-49cf-90db-0ce0d92bdcc8) |

## What was observed on a clean machine

Attempt 1:

- 1.5 min: `PHP interpreter not found in container`

Attempt 2:

- 2 min: `PHP not available on system - needed to download static binary`
- `PHP undefined array key and deprecated substring warnings on install.php`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
