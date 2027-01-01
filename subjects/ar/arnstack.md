# arnstack

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/fossasia/arnstack, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/arnstack

## Pinned environment

- Project commit: `635040bd94f9fa8af423584c8825d75a99cef7a2`
- Test commit: `635040bd94f9fa8af423584c8825d75a99cef7a2`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.1 to 3.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2.5 | 3.3 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/ee8e7504-bbd4-4d1b-95bb-3a13ea649e78) |
| 2 | pass | 100 | 0.6 | 2.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/3b2a83b7-de5e-49d3-bc2a-1ffb3f59f9bd) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js v18.19.1 lacks styleText from node:util (needs Node 22+), bundled in skills dep's @clack/core.mjs and @clack/prompts.mjs`
- 1 min: `Node.js v18.19.1 lacks crc32 from node:zlib (needs Node 22+), bundled in skills dep's wellknown.mjs`

Attempt 2:

- 7 min: `Node.js v18.19.1 in container does not meet the >=22.20.0 requirement; the skills dependency imports node:util.styleText which is unavailable in Node.js 18`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
