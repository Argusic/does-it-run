# autotag

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/autotag-dev/autotag, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/autotag

## Pinned environment

- Project commit: `84b4aa6b0cbb8f26ff405218ccc83f58a751309c`
- Test commit: `84b4aa6b0cbb8f26ff405218ccc83f58a751309c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 1.6 to 1.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 1.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/42f66086-aff4-4af6-8319-8f20ec4a2b76) |
| 2 | pass | 100 | 2 | 1.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/aa51952f-353d-484d-b7ce-881eac06e90b) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Git user identity not configured, causing all git operations in tests to fail with 'Author identity unknown'`

Attempt 2:

- 2 min: `Go compiler not found in PATH`
- 1 min: `Tests failed due to missing git user config`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
