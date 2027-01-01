# aura-domu

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/krystianokris/aura-domu, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/aura-domu

## Pinned environment

- Project commit: `48babb1a87a3fe992f40c4436bd26a6a033bc7d5`
- Test commit: `48babb1a87a3fe992f40c4436bd26a6a033bc7d5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 43 to 45.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 41 | 45.9 | 6 | 6 | standard | reviewed on 2026-12-30 | [run](https://argusic.com/run/78009faa-7118-4ce3-9b22-976693bfbc9a) |
| 2 | pass with mocks | 92 | 3 | 43 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/22f0a988-48e5-4925-8909-384765db0962) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `help/pages.js and help/markdown.js with ESM syntax were treated as CommonJS by Node 18 when imported from .mjs test file`
- 15 min: `crypto undefined in vm sandbox , Node 18 globalThis.crypto (node:crypto module) can't cross vm context boundary`
- 2 min: `t.mock.timers.enable({apis:[...]}) API not supported in Node 18.19.1`
- 15 min: `t.mock.timers.tick() doesn't fire timers created inside vm.createContext sandbox in Node 18`
- 2 min: `same vm mock timer limitation in notices-clear-199.test.mjs`
- 2 min: `process.getBuiltinModule is a Node 22+ API`

Attempt 2:

- 3 min: `System Node.js v18.19.1 lacks MockTimers object-based API, process.getBuiltinModule, and ESM/CJS interop for help/pages.js`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
