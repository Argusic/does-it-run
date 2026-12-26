# zero

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Twigpine/zero, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/run/7283309d-68ef-49b5-b173-eaf58c94ff0d

## Pinned environment

- Project commit: `99721c762f37cd43ac511007a5f51d1846df959e`
- Test commit: `99721c762f37cd43ac511007a5f51d1846df959e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 8.4 to 9.3 minutes
- Methodology: version 1.7, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 9 | 9.3 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/7283309d-68ef-49b5-b173-eaf58c94ff0d) |
| 2 | pass | 100 | 10 | 8.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f3fb489b-426d-457c-82a6-730a30cb8a31) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go toolchain not found on PATH`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
