# tunwg

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ntnj/tunwg, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/tunwg

## Pinned environment

- Project commit: `51f78dd9828dec94884cd7a6d64fdf7393e543ce`
- Test commit: `51f78dd9828dec94884cd7a6d64fdf7393e543ce`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4.3 to 20.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 4.3 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/faf562ea-c52c-4e51-90f3-cbdf62169f6e) |
| 2 | pass | 100 | 23 | 20.3 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/00326dfd-396b-46b8-82ee-a8b426c9a656) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go not installed in environment`

Attempt 2:

- 10 min: `V 0.5.3 does not recognize .go file extension (project sources use .go, V now requires .v); renaming to .v broke module resolution`
- 5 min: `VPM (vpm.vlang.io) returns HTTP 502; cannot fetch external dependencies (wireguard, netstack, tcpproxy, etc.)`
- 3 min: `V 0.5.3 syntax incompatible with project's older V syntax (package main, func main not valid in script mode)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
