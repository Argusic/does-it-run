# news-crawl

**Verdict: runs with mocks.** Argusic Score 56 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/commoncrawl/news-crawl, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/news-crawl

## Pinned environment

- Project commit: `8c08c28f67f28c09976c8b10ac48a7a483845aca`
- Test commit: `8c08c28f67f28c09976c8b10ac48a7a483845aca`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 2; wall time 2.6 to 68.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 25 | 68.9 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/c611878d-ff21-41fb-ba61-78fe069eb246) |
| 2 | fail | 20 | n/a | 2.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/cbb9c86d-705f-4b0b-9d1d-fdbb1e46e1b8) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `OpenSearch bulk response parse NPE (bir is null) in StatusUpdaterBolt`
- 2 min: `Search response NPE: TotalHits.relation was null`
- 8 min: `Aggregations parse failures: unknown field partition / Could not parse aggregation keyed as [partition]`
- 1 min: `Mock returned 501 for HEAD /status (index-existence check)`
- 3 min: `No system root; java/Hadoop native libs unavailable via PATH`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
