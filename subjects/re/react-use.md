# react-use

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/streamich/react-use, licensed Unlicense, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/react-use

## Pinned environment

- Project commit: `fbe99c6327e6af94df03bc8bd6ecc5e3ff04fbcc`
- Test commit: `fbe99c6327e6af94df03bc8bd6ecc5e3ff04fbcc`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 5.9 to 5.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2.5 | 5.9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/699868b6-c2fb-4f96-bfd2-b67d6d2ead40) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `yarn not installed in container (needed by project)`
- 0.3 min: `@semantic-release/npm@12.0.2 requires node >=20.8.1 but container has node 18.19.1`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
