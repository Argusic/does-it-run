# mnemo

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/zaydmulani09/mnemo, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/mnemo

## Pinned environment

- Project commit: `5b4c60c051c41211f383b7d9683f052654e8576b`
- Test commit: `5b4c60c051c41211f383b7d9683f052654e8576b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3.3 to 7.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.6 | 3.3 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/e5b76dc0-cb03-4177-baf2-337f4a9ec974) |
| 2 | pass | 100 | 7 | 7.4 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/9bbed249-7aba-425f-b609-479a5fad1081) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `Mock LLM server responded without a 'role' field in the chat message, causing serde deserialization failure of ChatResponse in the Rust client, which made extract_with_fallback silently return empty entities`
- 1 min: `RetrievalQuery required all fields to be present in the JSON body (no serde default), mismatch with API docs that list defaults`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
