# doska

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/romenkova/doska, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/doska

## Pinned environment

- Project commit: `53ecbc1833747bc4f261773192037126cc50e7ca`
- Test commit: `53ecbc1833747bc4f261773192037126cc50e7ca`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4.7 to 4.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 4.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/6e738321-b24f-47e0-bcec-c074314ddf0f) |
| 2 | pass | 100 | 25 | 4.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/4a64a658-2499-4ce4-8728-1159505eafb9) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `pnpm was not installed , missing from $PATH in container with Node 18`
- 2 min: `Node.js v18 too old , project requires >=22`
- 3 min: `rolldown native binding @rolldown/binding-linux-x64-gnu missing in pnpm install (optional dep skipped)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
