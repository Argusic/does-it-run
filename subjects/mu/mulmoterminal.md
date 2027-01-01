# mulmoterminal

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/receptron/mulmoterminal, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/mulmoterminal

## Pinned environment

- Project commit: `48aa559a6e1a20dbaa9cb1533a1b6e7b29a1a83b`
- Test commit: `48aa559a6e1a20dbaa9cb1533a1b6e7b29a1a83b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 26.7 to 59.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1 | 59.6 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/0e49edc0-93be-47b1-b491-09ee718a3cfb) |
| 2 | pass | 100 | 13 | 26.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/db4edce1-a18e-4b87-8582-c3eb6a7c5c55) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Node.js v18.19.1 installed; project requires >=22.12`
- 1 min: `yarn not found`
- `test/bin/probe-bind-host.spec.ts: 1 test fails with EADDRNOTAVAIL for IPv6 address 0:0:0:0:0:0:0:1`
- `test/server/config/config-reload.spec.ts: 5 tests fail in --pool threads due to module-caching race (vi.resetModules not clearing)`
- `9 session tests using takeScratchHome fail in threads pool due to shared env state`

Attempt 2:

- 4 min: `Node v18.19.1 is too old (requires >=22.12)`
- 1 min: `npm install failed with peer dependency conflict (@xterm/addon-canvas@0.7.0 needs @xterm/xterm@^5.0.0, project has ^6.0.0)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
