# tailchrome

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/dantraynor/tailchrome, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/tailchrome

## Pinned environment

- Project commit: `d1626b5165546eaeb538c920faf922c7bd06f19f`
- Test commit: `d1626b5165546eaeb538c920faf922c7bd06f19f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 7.1 to 7.1 minutes
- Methodology: version 1.4, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Run page |
|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 6.7 | 7.1 | 3 | 3 | [run](https://argusic.com/run/9cf553f9-06cc-4571-b368-a6ffd275b2da) |

## What was observed on a clean machine

Attempt 1:

- 2.5 min: `No Go 1.26.6 installed in container`
- 1.5 min: `Node v18.19.1 too old for project (needs >=20.19.0)`
- 0.5 min: `pnpm not installed globally (no root)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
