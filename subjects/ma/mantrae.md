# mantrae

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/MizuchiLabs/mantrae, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/mantrae

## Pinned environment

- Project commit: `10e1ee319e7e2ac5fbab1db8bf14ba275c72c024`
- Test commit: `10e1ee319e7e2ac5fbab1db8bf14ba275c72c024`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 6.9 to 10.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 10.8 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/784c80f8-02b7-496f-bb78-d879351284b3) |
| 2 | pass | 100 | 7 | 6.9 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/de517652-0d36-4395-9369-524ada7b9b5e) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Go compiler not pre-installed`
- 1 min: `Node.js v18 too old for rolldown (needs node:util.styleText from Node 22+)`
- 0.5 min: `Initial pnpm install under Node 18 downloaded wrong native bindings for rolldown`

Attempt 2:

- 0.5 min: `Go toolchain not installed in container`
- 0.3 min: `pnpm not installed for building frontend`
- 1 min: `Node.js v18 too old for rolldown bundler (needs >=20.19)`
- 0.5 min: `Missing rolldown native binding (rolldown-binding.linux-x64-gnu.node)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
