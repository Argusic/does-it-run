# build

**Verdict: runs with mocks.** Argusic Score 56 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/netlify/build, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/build

## Pinned environment

- Project commit: `227492a17c9821682390f6b7554bd69dfa282d9e`
- Test commit: `227492a17c9821682390f6b7554bd69dfa282d9e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 2; wall time 13.3 to 27.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 18 | 27.7 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/a77589ce-20fc-4c55-8d9e-7e072ae60a23) |
| 2 | fail | 20 | n/a | 13.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/418b6777-fcee-4413-b8c9-546b15e8320f) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `System Node.js is v18.19.1 but project requires >=22.12.0`
- 2 min: `Shallow clone with 1 commit broke git-utils tests referencing historic SHAs`
- 3 min: `unzip command not found, causing 200+ zip-it-and-ship-it test failures`
- `npm version 10.9.9 instead of required >=11 (devEngines warning)`
- `deno not available; edge-bundler 2 tests fail without it`
- `config log test 'Prints colors' fails due to NO_COLOR warning stderr polluting JSON parse`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
