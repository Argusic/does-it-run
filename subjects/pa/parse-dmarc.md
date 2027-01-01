# parse-dmarc

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/dmarcguardhq/parse-dmarc, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/parse-dmarc

## Pinned environment

- Project commit: `cb4a8b8ca6b5323aa80dd199a9e196de23e9f203`
- Test commit: `cb4a8b8ca6b5323aa80dd199a9e196de23e9f203`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3.9 to 6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 6 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/367e0319-f4cb-45fe-afc3-f38e9c211b36) |
| 2 | pass | 100 | 5 | 3.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/2c93f878-19f0-4e4f-b3ee-88118fe14791) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Go not found in container`
- 1 min: `bun not found in container`
- 1 min: `Node.js v18 too old (requires >=22)`

Attempt 2:

- 1 min: `Go programming language (go.dev) compiler not pre-installed`
- 0.5 min: `unzip not available for bun install script`
- 0.5 min: `System Node.js v18.19.1 too old for vite 8.3.0 (requires Node 22+)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
