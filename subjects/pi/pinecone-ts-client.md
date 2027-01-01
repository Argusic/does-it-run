# pinecone-ts-client

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/pinecone-io/pinecone-ts-client, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/pinecone-ts-client

## Pinned environment

- Project commit: `fca1f72ba40a2a7b2ea57f841d7b4424c8eeb017`
- Test commit: `fca1f72ba40a2a7b2ea57f841d7b4424c8eeb017`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 2.5 to 4.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 2.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/0e0f5cbc-3088-427d-ae62-4cbdce32c4db) |
| 2 | pass with mocks | 92 | 5 | 4.3 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/d39b60af-66ee-41cf-9526-c768511acfcb) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `Node.js v18.19.1 is installed but project requires >=22.0.0, and npm 11.19.0 requires >=22.9.0`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
