# freebucks-proxy

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/trefeon/freebucks-proxy, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/freebucks-proxy

## Pinned environment

- Project commit: `ef655964ed9a4d0fe289c5cf81448d88a1743496`
- Test commit: `ef655964ed9a4d0fe289c5cf81448d88a1743496`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 5.8 to 5.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 4 | 5.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/0bdc7690-942b-4bf4-b800-130aa8bc788c) |
| 2 | pass | 100 | 6 | 5.8 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/b542a2af-25dd-47c3-bbbe-38a505100aeb) |

## What was observed on a clean machine

Attempt 2:

- 3 min: `Go 1.26 not pre-installed`
- `Frontend svelte-check out of memory (container RAM limit)`
- 2 min: `Node.js 18 too old for tailwindcss native bindings`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
