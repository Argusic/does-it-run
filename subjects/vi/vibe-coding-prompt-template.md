# vibe-coding-prompt-template

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/KhazP/vibe-coding-prompt-template, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/vibe-coding-prompt-template

## Pinned environment

- Project commit: `db481763c24e2b66b919f9d40aa42b16409a62d7`
- Test commit: `db481763c24e2b66b919f9d40aa42b16409a62d7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 2.7 to 5.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.15 | 5.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/74634ba6-7149-4095-ab18-9c6d8d010660) |
| 2 | pass | 100 | 3.2 | 2.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/a22ab0f4-4691-459c-ab22-640139962c02) |
| 3 | pass | 100 | 0.15 | 2.8 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/6cd65b59-639f-400d-8930-80d14514d133) |

## What was observed on a clean machine

Attempt 1:

- 4 min: `Test 24 failed: scaffold fills app name and commands deterministically , AGENTS.md did not include phase value`

Attempt 2:

- 2 min: `test failure: 'scaffold fills app name and commands deterministically' , AGENTS.md template missing [Discovery / Foundation / Core MVP / Polish / Launch] placeholder for prd.phase fill`

Attempt 3:

- 5 min: `AGENTS.md template missing phase placeholder , test 'scaffold fills app name and commands deterministically' failed because buildFillMap maps [Discovery / Foundation / Core MVP / Polish / Launch] but no template used it`
- 3 min: `npm test script glob not expanding , node --test with quoted glob fails in sh (node 18 lacks native glob support)`
- `Package smoke test (test:package) cannot find npm CLI , script resolves /usr/bin/node_modules/npm/bin/npm-cli.js but container npm is at /usr/bin/npm`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
