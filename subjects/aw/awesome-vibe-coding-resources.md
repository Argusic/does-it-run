# awesome-vibe-coding-resources

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/acvnace/awesome-vibe-coding-resources, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/awesome-vibe-coding-resources

## Pinned environment

- Project commit: `f0fbd88e2a1f522ee3bcb9822bf218dcd2859805`
- Test commit: `f0fbd88e2a1f522ee3bcb9822bf218dcd2859805`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 0.6 to 1.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1.2 | 0.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/91e6c7e7-fe39-4464-b41a-cb93330bec13) |
| 2 | pass | 100 | 0 | 1.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/67fafa3e-5da6-4977-ae03-37915c627270) |

## What was observed on a clean machine

Attempt 2:

- `scripts/merge-pr requires gh (GitHub CLI) which is not in the container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
