# dsh-rewind

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/SiriLee/dsh-rewind, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/dsh-rewind

## Pinned environment

- Project commit: `dcb67f36ace3e780908f99ab13937c0342568640`
- Test commit: `dcb67f36ace3e780908f99ab13937c0342568640`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2 to 3.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/dc8e0ecf-9109-47fa-9d62-accf0a9a45da) |
| 2 | pass | 100 | 4 | 3.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/5abf7e76-35ca-4606-a2a5-66a832317921) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `System Node.js v18.19.1 is too old; 'node:util' does not export 'styleText' (needed by rolldown via vitest)`
- 0.3 min: `Initially installed with Node 18; rolldown failed to find native binding @rolldown/binding-linux-x64 because optional deps were wrong`

Attempt 2:

- 3 min: `Container Node.js v18.19.1 is too old for project dependencies (vitest 4.x needs >=20, jsdom 30.x needs >=22, session-encode.mjs needs zstdCompress from node:zlib added in Node 23+)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
