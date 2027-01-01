# testsprite-cli

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/TestSprite/testsprite-cli, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/testsprite-cli

## Pinned environment

- Project commit: `1921dcfe25d943ee94cf95e41af5ed87190ca793`
- Test commit: `1921dcfe25d943ee94cf95e41af5ed87190ca793`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, run with mocked services, real run
- Valid runs: 3; wall time 10.4 to 87.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | timeout | none | n/a | 87.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/74282be7-7e7c-4547-9bab-297cc75705a4) |
| 2 | pass with mocks | 92 | 9 | 10.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/9cf63cc4-53e3-49eb-9b28-b50513239ca0) |
| 3 | pass | 100 | 5 | 27.7 | 4 | 4 | standard | reviewed on 2026-12-26 | [run](https://argusic.com/run/a3f80f9b-c2ab-4916-b46a-5277ef586db9) |

## What was observed on a clean machine

Attempt 2:

- 4 min: `7 ticker tests failed because NO_COLOR=1 leaked from the container env into ticker.ts's isNoColor() check, making TTY-mode tests enter NO_COLOR mode`

Attempt 3:

- 2 min: `Node.js version 18.19.1 found but project requires ^20.19.0 || ^22.13.0 || >=24`
- 1 min: `.npmrc sets engine-strict=true, blocking install on Node 18`
- 1 min: `npm run test used system node (v18) via #!/usr/bin/env node shebang, causing 'styleText' not found and 'File is not defined' errors in vitest/rolldown/undici`
- 1 min: `NO_COLOR=1 environment variable caused 7 ticker TTY tests to fail (suppressAnsi path taken instead of ANSI rawWrite path)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
