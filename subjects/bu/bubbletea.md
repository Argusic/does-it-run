# bubbletea

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/charmbracelet/bubbletea, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/bubbletea

## Pinned environment

- Project commit: `96d69d2f7eb182bb311be08fc56ed2c208239aff`
- Test commit: `96d69d2f7eb182bb311be08fc56ed2c208239aff`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 9.5 to 9.7 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 9.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/38ad2919-8551-4d62-b347-a3cf26e2235d) |
| 2 | pass | 100 | 7 | 9.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/c1db4d88-4602-4a3f-ba58-60611d7b4dc1) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `Go toolchain not installed in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
