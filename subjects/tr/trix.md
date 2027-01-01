# trix

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/basecamp/trix, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/trix

## Pinned environment

- Project commit: `d7c1298088d97686273e1459975f2c8bdb296b58`
- Test commit: `d7c1298088d97686273e1459975f2c8bdb296b58`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 5.7 to 7.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/0cfe61b1-5605-4d54-a008-e09c13a98fa9) |
| 2 | pass | 100 | 2.5 | 7.4 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/b62dccc7-cafa-4e92-990b-d4db7ba8ce90) |
| 3 | pass | 100 | 3 | 5.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/3c1f4c72-0dd0-4def-a666-07f4c93ca6a6) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `yarn not found in PATH`
- 1 min: `pretest script fails due to missing Ruby (rake step)`

Attempt 2:

- 2 min: `yarn not found - package.json scripts reference yarn run but yarn is not installed`
- 5 min: `build OOM during terser minification step (SIGKILL 137)`
- `ruby/rake not available - build-ruby fails silently`

Attempt 3:

- 1 min: `yarn: not found`
- 4 min: `yarn build exited 127 at rake -C action_text-trix sync: rake/Ruby not installed`
- 2 min: `Playwright Chromium browser was not installed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
