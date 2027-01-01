# motion-skills

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/iart-ai/motion-skills, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/motion-skills

## Pinned environment

- Project commit: `eaa73411fc299ef205c89ada88f0d74f018378d1`
- Test commit: `eaa73411fc299ef205c89ada88f0d74f018378d1`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 4 to 6.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/fcf4ae92-5fa8-4ebc-805c-25c71be516cf) |
| 2 | pass | 100 | 0.5 | 4.4 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/fca7459f-cc0a-48b6-8a6a-502daabadfa0) |
| 3 | pass | 100 | 2 | 6.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/03bd0254-120a-4e95-985f-4fa7e8876744) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Node.js v18.19.1 is below the minimum requirement (>=20 for iart-motion, >=22.20.0 for npx skills CLI). The skills CLI crashes with SyntaxError on import { styleText } from 'node:util' on Node 18.`

Attempt 2:

- `Node.js v18.19.1 below engine requirement >=20`
- `Install worked with EBADENGINE warnings`
- `Playwright requires Node.js >=20, seek-shot.sh can't run`
- `cross-spawn@7.0.6 has 1 critical vuln (Windows-only)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
