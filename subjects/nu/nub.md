# nub

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/nubjs/nub, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/nub

## Pinned environment

- Project commit: `e283bac7611a071da24214b248c3b1cba830990b`
- Test commit: `e283bac7611a071da24214b248c3b1cba830990b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 2; wall time 32.6 to 37.5 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 32 | 32.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/4f355fc2-6652-4caf-8c1e-90b933bdee1c) |
| 2 | fail | 20 | n/a | 37.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/edeeab21-0381-4cdd-8624-91cefcc6274c) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `npm install -g @nubjs/nub failed with EACCES permission denied on /usr/local/lib/node_modules`
- 1 min: `Tests failed with system Node v18 (requires >=22)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
