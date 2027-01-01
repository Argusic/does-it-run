# react-router

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/remix-run/react-router, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/react-router

## Pinned environment

- Project commit: `246ddbeced9c2a02bd1de6ae87c5b6ce17225755`
- Test commit: `246ddbeced9c2a02bd1de6ae87c5b6ce17225755`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 8.7 to 84.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 44 | 84.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/0c9cbc8e-b613-4fe2-9f32-cc8ee3ff3745) |
| 2 | pass | 100 | 15 | 8.8 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/eb005541-8658-4fab-8397-d0288bb5a60a) |
| 3 | pass | 100 | 1 | 8.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/04e73faa-ce6e-4f98-be09-0d2aeaccfc14) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Node.js 18.19.1 is below the required >=22.22.0`
- `Flaky timeout in special-characters-test.tsx when run in full suite (2 tests failed once)`

Attempt 2:

- 2 min: `Node.js v18.19.1 is below the required >=22.22.0`
- 1 min: `rolldown native binding missing (optional dependency not pulled)`

Attempt 3:

- 1 min: `Node v18.19.1 was present but package.json requires Node >=22.22.0, and pnpm was not installed while packageManager pins pnpm@11.7.0.`
- `The first toolchain setup command exited 2 because /bin/sh does not support set -o pipefail.`
- `The first timed install attempt exited 127 because /usr/bin/time is absent.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
