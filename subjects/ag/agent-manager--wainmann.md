# agent-manager

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/wainmann/agent-manager, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/run/8c8999af-92af-4a31-af75-6059dccb04dd

## Pinned environment

- Project commit: `cf2ea4030efa36941f0b40dd117ab30f0da6e7be`
- Test commit: `cf2ea4030efa36941f0b40dd117ab30f0da6e7be`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 2; wall time 29 to 46.7 minutes
- Methodology: version 1.7, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 46.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/8c8999af-92af-4a31-af75-6059dccb04dd) |
| 2 | pass | 100 | 8.5 | 29 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/6a4fc6fa-35a6-4624-918e-452bd75beb88) |

## What was observed on a clean machine

Attempt 2:

- 4.5 min: `tmux not pre-installed; built from source (libevent 2.1.12 + ncurses 6.5 statically compiled) - took ~4 min`
- `TestFillBackdropRedrawsNarrowKeycap fails: emoji combining sequence rendered differently - locale only has C.UTF-8, en_US.UTF-8 requires root`
- `Three tmux tests flake under concurrent execution due to socket conflicts (pass when run individually)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
