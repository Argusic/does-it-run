# chromadb-admin

**Verdict: runs with mocks.** Argusic Score 86 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/flanker/chromadb-admin, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/chromadb-admin

## Pinned environment

- Project commit: `efe867c86c78683d90b0eb74b88b351fc08f0b5f`
- Test commit: `efe867c86c78683d90b0eb74b88b351fc08f0b5f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, run with mocked services
- Valid runs: 2; wall time 11.8 to 13.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 80 | 7 | 11.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/0d2a16fb-2c9a-4970-94cd-90b2775c914d) |
| 2 | pass with mocks | 92 | 2.5 | 13.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/dcdaef3d-a1da-4183-bb61-0ef72389768d) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `API collections route threw error on unhandled exception, crashing the server instead of returning a 500 response`

Attempt 2:

- 5 min: `Next.js build was killed due to memory constraints on first attempt; succeeded when NODE_OPTIONS='--max-old-space-size=4096' was used.`
- 30 min: `ChromaDB Python server 1.5.9 (Rust-based) keeps crashing on POST requests with data; 0.5.20 (Python-based) crashes due to IPv6 binding issue and cannot be used as a persistent server in this environment.`
- 5 min: `The chromadb JS client v2.4.6 sends GET requests for /count endpoint, which was initially not handled by the mock.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
