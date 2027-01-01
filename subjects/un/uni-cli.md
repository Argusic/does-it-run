# Uni-CLI

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/olo-dot-io/Uni-CLI, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/uni-cli

## Pinned environment

- Project commit: `aed1a389b74818de22c3eb2593f4fd5dac016989`
- Test commit: `aed1a389b74818de22c3eb2593f4fd5dac016989`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 12.5 to 20 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 42 | 20 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/03f26bd1-646a-4a70-ae7b-77e9f5628829) |
| 2 | pass | 100 | 12 | 12.5 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/8a3e16ac-4575-4fa9-b311-5ed7e6c1ad1f) |

## What was observed on a clean machine

Attempt 1:

- 4 min: `System node v18.19.1 is below the project minimum v22.19 , npm install, build, and tests all fail without a compatible Node`

Attempt 2:

- 1 min: `Node.js v18.19.1 installed but project requires >=22.19.0`
- 1 min: `npm 9.2.0 installed but project requires npm 11.x`
- 3 min: `Rust toolchain not installed (required for native sidecars)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
