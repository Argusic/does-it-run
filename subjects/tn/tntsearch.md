# tntsearch

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/teamtnt/tntsearch, licensed MIT, written in PHP.

Evidence and recordings: https://argusic.com/subject/tntsearch

## Pinned environment

- Project commit: `15191a83df525453ab310bbfb6b5097487d32692`
- Test commit: `15191a83df525453ab310bbfb6b5097487d32692`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 2.2 to 21.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 21.2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/7554714b-5e19-4004-a38a-70b4d099a16b) |
| 2 | pass | 100 | 4 | 5.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/22f68de4-8d3c-418e-8ed7-769a37d2d92f) |
| 3 | pass | 100 | 3.5 | 2.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/89f96cf3-708f-432e-892b-5a7288d71183) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `TNTGeoSearchTest::testFindNearestAtExactIndexedLocationIsReturned failed: PDO returned doc_id as string but assertContains uses strict identity`
- 8 min: `6 TNTIndexerTest tests + 1 TNTSearchTest failed: RedisEngine connection refused (no Redis server in container)`

Attempt 2:

- 2 min: `PHP CLI not installed in container`
- 1 min: `Redis not available - test config defaulted to RedisEngine`

Attempt 3:

- 1 min: `RedisEngine requires a Redis server at 127.0.0.1:6379 which is not available`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
