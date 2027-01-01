# PteroStats

**Verdict: runs with mocks.** Argusic Score 71 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/HirziDevs/PteroStats, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/pterostats

## Pinned environment

- Project commit: `2e1e5f08c9292863855fc9fbe5fb3ec391681971`
- Test commit: `2e1e5f08c9292863855fc9fbe5fb3ec391681971`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 2.8 to 3.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 50 | 5 | 3.3 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/99abdc7b-2cab-44b4-82bd-11abf40dfb47) |
| 2 | pass with mocks | 92 | 0.1 | 2.8 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/7705b99d-cd09-432e-b76a-85281e95497c) |

## What was observed on a clean machine

Attempt 1:

- `Discord TokenInvalid: discord.js requires a real Discord bot token to connect to Discord's WebSocket gateway`

Attempt 2:

- `Node-1 and Node-2 Wings status check failed (expected - mock domains)`
- `Error recovery path in sendMessage.js:74 tries to access nodes.length when nodes is undefined`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
