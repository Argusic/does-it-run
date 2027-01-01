# ccpm

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/automazeio/ccpm, licensed MIT, written in Shell.

Evidence and recordings: https://argusic.com/subject/ccpm

## Pinned environment

- Project commit: `7d7e4623bc6d4c0c9ba66ca6bfecd7e5261dc697`
- Test commit: `7d7e4623bc6d4c0c9ba66ca6bfecd7e5261dc697`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 1.3 to 4.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2.7 | 4.3 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/2e8735a8-ae55-41ef-b565-3eb96bb5d984) |
| 2 | pass | 100 | 0.5 | 2.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/a22602b6-2042-4330-b555-a3920b4b6048) |
| 3 | pass | 100 | 5 | 1.3 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/66d155dc-098d-4e10-b6f7-5169fc3dcfd9) |

## What was observed on a clean machine

Attempt 1:

- 1.2 min: `GitHub CLI (gh) not in PATH at start; sudo not available for apt-get install`
- `GitHub authentication unavailable non-interactively in sandbox`

Attempt 3:

- 5 min: `GitHub CLI (gh) not available for install - no root access`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
