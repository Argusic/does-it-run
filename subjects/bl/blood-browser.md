# blood-browser

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/context-dot-dev/blood-browser, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/blood-browser

## Pinned environment

- Project commit: `7930f96fe879378198cea02b83ea434246986418`
- Test commit: `7930f96fe879378198cea02b83ea434246986418`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 1.9 to 4.8 minutes
- Methodology: version 1.7, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 1.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/d3638840-0bae-491c-ae40-5a1ecdce8444) |
| 2 | pass | 100 | 5 | 4.8 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/4f930f7b-c398-4777-8832-a260545bcb25) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js v18 lacks global WebSocket constructor, causing CDP depth test failure`

Attempt 2:

- 1.5 min: `Node.js 18 doesn't have built-in WebSocket global (needed for CDP tests)`
- 0.5 min: `Node.js 18 doesn't have zlib.crc32 (needed for PNG encoding in tests)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
