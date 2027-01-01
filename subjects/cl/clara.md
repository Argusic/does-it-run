# clara

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/sherwinvishesh/clara, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/clara

## Pinned environment

- Project commit: `9ed268ce9bc70b87d7ec55d5100e32ef30e47e65`
- Test commit: `9ed268ce9bc70b87d7ec55d5100e32ef30e47e65`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 48.3 to 76.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 48.3 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/c385e5fb-2acd-4478-9228-ae59420bd7d8) |
| 2 | pass | 100 | 0.15 | 76.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/fefc01d6-cc54-4a53-a4b0-45bdb060a2fc) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js v18 installed but project requires Node >=22`
- 1 min: `npm ci with ignore-scripts=true did not install optional native binding @rolldown/binding-linux-x64-gnu`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
