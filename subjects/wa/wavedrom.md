# wavedrom

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/wavedrom/wavedrom, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/wavedrom

## Pinned environment

- Project commit: `142dd41870bcca7450f55c970d9e3c8070deeb05`
- Test commit: `142dd41870bcca7450f55c970d9e3c8070deeb05`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 2.2 to 3.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 7 | 3.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/0c999566-fc46-4a12-a5b5-70ee99165b03) |
| 2 | pass | 100 | 2.5 | 2.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/09a7ab8e-07f1-4671-842e-1edf1e1ff467) |
| 3 | pass | 100 | 3.5 | 3.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/66b42818-f161-4877-978e-b0c206fb87cc) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Container Node v18.19.1 does not satisfy package.json engines requirement >=20; c8@12.0.0 needs >=20.19 and mocha@12.0.0 needs >=20.19`

Attempt 2:

- 1.5 min: `system Node.js v18.19.1 is below project minimum >=20; npm install fails at runtime with ESM import errors`

Attempt 3:

- 3 min: `Node.js v18 present but project requires >=20; dev tooling (mocha 12, c8 12, chai 6) all ESM-only and incompatible with Node 18`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
