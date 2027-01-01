# lavish-axi

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/kunchenguid/lavish-axi, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/lavish-axi

## Pinned environment

- Project commit: `5f0be78ff9efa0e25a1bdc1bebd4bdce2aae047d`
- Test commit: `5f0be78ff9efa0e25a1bdc1bebd4bdce2aae047d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 4.8 to 15.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3.5 | 4.8 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/47688e51-4ce7-42e7-9b0f-fa172de4a7e2) |
| 2 | fail | 20 | n/a | 15.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/d70037e5-7628-44fc-85bf-cbec990e6033) |
| 3 | pass | 100 | 1 | 10.2 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/744dd846-9caa-4bf7-8f1e-14ab944c541a) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `pnpm not found in PATH`
- `Node v18.19.1 < required v22 (engine warning)`

Attempt 3:

- 1 min: `Node.js v18.19.1 is installed but the project requires >=22`
- 0.5 min: `pnpm is not installed`
- `IPv6 loopback (::1) is disabled in this container, causing 3 test failures in server-bind-durability tests`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
