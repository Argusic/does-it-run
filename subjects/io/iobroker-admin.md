# ioBroker.admin

**Verdict: runs.** Argusic Score 75 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ioBroker/ioBroker.admin, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/iobroker-admin

## Pinned environment

- Project commit: `ca89ef8e5a800f9524f8291b9b02189c55f85563`
- Test commit: `ca89ef8e5a800f9524f8291b9b02189c55f85563`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 7.3 to 18.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3.5 | 7.3 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/8370c9c4-7719-4788-8af7-254cd0ed144e) |
| 2 | fail | 50 | 18 | 18.5 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/5d1d8e2d-8813-4946-a2bd-9ca4df2cf518) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `Node.js v18 is too old (requires >=22)`
- 0.5 min: `TypeScript build emitted no JS files on first run`
- 1 min: `Puppeteer Chrome install failed: no unzip/yauzl`
- 1.5 min: `js-controller requires Node >=22.19.0, had v22.14.0`

Attempt 2:

- 2 min: `System Node.js v18 is too old (requires >=22)`
- 1 min: `rolldown native binding @rolldown/binding-linux-x64-gnu not installed (npm optional dependency bug)`
- 3 min: `Integration tests fail: js-controller requires 'setup first' on fresh install, then a running controller with DBs`
- `GUI tests fail: Chrome browser not found (puppeteer browsers not installed)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
