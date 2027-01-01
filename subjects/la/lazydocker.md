# lazydocker

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/jesseduffield/lazydocker, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/lazydocker

## Pinned environment

- Project commit: `596fd59df6b088bb1e38c5bb08cd4fbf28b3ebfb`
- Test commit: `596fd59df6b088bb1e38c5bb08cd4fbf28b3ebfb`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 1.7 to 2.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 4 | 1.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/7c22c3ac-4800-4e81-b2ef-599de3ce7154) |
| 2 | pass | 100 | 5 | 2.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/a1c9a3f9-9e1b-42ed-a362-08e883380fd5) |
| 3 | pass | 100 | 0.7 | 2.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/793eb740-d3b8-4666-878b-ce5224ae41df) |

## What was observed on a clean machine

Attempt 3:

- 0.5 min: `Go compiler not installed in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
