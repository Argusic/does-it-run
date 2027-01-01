# zvec-grep

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/zvec-ai/zvec-grep, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/zvec-grep

## Pinned environment

- Project commit: `4c5b1a00402fa843c21ab81c03771a4f037b26c7`
- Test commit: `4c5b1a00402fa843c21ab81c03771a4f037b26c7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 20.6 to 53.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 53.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/05ab1ef5-aef7-42fd-b516-ae8324056376) |
| 2 | pass | 100 | 2 | 20.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/a9fe7b95-4ef7-405d-9cfb-55533dfa1587) |
| 3 | pass | 100 | 29 | 32.2 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/8919bd0b-ace4-4b6b-b30a-709a27ee2384) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `Node.js v18.19.1 installed but project requires >=22`
- `2 shutdown origin tests fail for IPv6 ::1 loopback`

Attempt 2:

- `2 tests fail on IPv6 EADDRNOTAVAIL for ::1 in container without IPv6 loopback (shutdown-origin.test.mjs)`

Attempt 3:

- 5 min: `parseEnv is not available in Node.js 18 (src/cli/install.ts)`
- 10 min: `Promise.withResolvers, Array.prototype.toSorted, globalThis.crypto missing in Node.js 18 test runner`
- `IPv6 ::1 not available in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
