# everything

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/HeyPuter/everything, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/everything

## Pinned environment

- Project commit: `a7f61cdc2eee2957f579b242c0d4f4fe3331ce9c`
- Test commit: `a7f61cdc2eee2957f579b242c0d4f4fe3331ce9c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 1.7 to 8.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 3.3 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/367793a2-0dde-4769-a12a-4e87591932bb) |
| 2 | pass | 100 | 9 | 8.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/ea27b2a3-e87b-4ecb-af57-cae7dc0b9aa9) |
| 3 | pass | 100 | 5 | 1.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/8480336c-772c-44de-815f-c53090f1ba50) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node v18.19.1 too old for Vite 8.x/vitest 4.x dependencies (rolldown needs node:util.styleText)`

Attempt 2:

- 2 min: `Node.js v18 default is incompatible with vite 8/vitest 4 (requires >=20.19.0)`

Attempt 3:

- 3 min: `npm install with package-lock.json fails on Node 18 , vite 8.x / vitest 4.x / jsdom 29.x require Node >=20`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
