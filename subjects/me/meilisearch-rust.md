# meilisearch-rust

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/meilisearch/meilisearch-rust, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/meilisearch-rust

## Pinned environment

- Project commit: `14008e4aa0777872131fd01ed7e5ef2d2ef8663a`
- Test commit: `14008e4aa0777872131fd01ed7e5ef2d2ef8663a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 7.9 to 12.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2.5 | 7.9 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/9714e188-f541-44eb-aabe-8fa6371b1721) |
| 2 | pass | 100 | 12 | 12.8 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/a5fbb0e9-8f86-472d-b3ba-e112d64a4913) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `Test test_get_documents_with_error_hint_meilisearch_api_error failed due to Meilisearch 1.59.0 returning differently formatted error message (1-2 'id = 1' with backticks vs expected 1:3 id = 1)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
