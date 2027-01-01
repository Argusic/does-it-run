# code-cli

**Verdict: runs.** Argusic Score 96.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/autohandai/code-cli, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/code-cli

## Pinned environment

- Project commit: `a248656e78244f8387c0d0e436786fe801ad6599`
- Test commit: `a248656e78244f8387c0d0e436786fe801ad6599`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 34.8 to 75.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 16 | 75.8 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/99f592ee-db0f-407c-a9f9-688adcfeec16) |
| 2 | pass | 93.33 | 35 | 34.8 | 3 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/4a5e795a-84f8-4f9b-b45b-9b5fc7f9958a) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Project requires Node >=22 but container had Node 18 (no styleText export in node:util)`
- 1 min: `Bun not found in PATH`
- 10 min: `vitest 4.1.10 hangs/segfaults with large batch sizes (>~20 files) under Node 22 in this environment`
- `Bun test runner crashes on node-pty native module (uv_gettimeofday unsupported in Bun 1.4.5)`

Attempt 2:

- `Chrome not available in container , tests/browser/chrome.spec.ts times out`
- 2 min: `Bun not in PATH`
- 5 min: `Node v18 too old (missing styleText in node:util)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
