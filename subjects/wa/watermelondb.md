# WatermelonDB

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Nozbe/WatermelonDB, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/watermelondb

## Pinned environment

- Project commit: `5c463222ecd79928861385bac94b486fcc7623d4`
- Test commit: `5c463222ecd79928861385bac94b486fcc7623d4`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 4.2 to 36.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3.7 | 4.2 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/d41bb8c1-b234-4958-bc61-aa76b2062e49) |
| 2 | pass | 100 | 31 | 36.5 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/e3c35b73-6ab6-4388-954d-2d1a8dc5affb) |
| 3 | pass | 100 | 16 | 15.6 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/e37ab88d-2066-4f30-90a3-dca88b0f244d) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `npm install failed due to peer dependency conflicts with @testing-library/react-hooks requiring react ^16.9.0 || ^17.0.0 but react@18.3.1 installed`
- 1.5 min: `All 80 test suites failed with TypeError: Cannot read properties of undefined (reading AsymmetricMatcher) in jest-diff`

Attempt 2:

- 1 min: `yarn not installed globally and /usr/local is not writable (npm install -g yarn failed)`

Attempt 3:

- 2 min: `yarn not found in container`
- 3 min: `yarn.lock parsing failed with yarn v1 (Invalid value type)`
- 3 min: `better-sqlite3 native module failed to compile during npm install`
- 5 min: `Jest tests failed with TypeError: Cannot read properties of undefined (reading 'AsymmetricMatcher') in jest-diff`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
