# llm-ls

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/huggingface/llm-ls, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/llm-ls

## Pinned environment

- Project commit: `89fa8a2e89b0dc43d8aa2dafc0e923b43373ad09`
- Test commit: `89fa8a2e89b0dc43d8aa2dafc0e923b43373ad09`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 10.7 to 21.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 20 | 21.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/fba45e15-5afe-46e9-b41a-e4296065dbf0) |
| 2 | pass with mocks | 92 | 10 | 10.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/51f08e2b-4760-49d3-bd49-7f03994b027e) |

## What was observed on a clean machine

Attempt 1:

- 8 min: `No Rust toolchain in container; cargo/rustc missing on PATH`
- 12 min: `llm-ls/getCompletions rejected a request with -32602 missing field tokensToClear/contextWindow/tlsSkipVerifyInsecure because GetCompletionsParams fields are serialized camelCase by clients but those three fields lacked explicit serde rename`

Attempt 2:

- 2 min: `mock_server missing /generate route for TGI backend compatibility`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
