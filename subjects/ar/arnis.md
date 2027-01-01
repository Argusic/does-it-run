# arnis

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/louis-e/arnis, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/arnis

## Pinned environment

- Project commit: `fc19146b3f72ee4a87d4fd158558eb4e6d6fbe29`
- Test commit: `fc19146b3f72ee4a87d4fd158558eb4e6d6fbe29`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 8.8 to 19.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 19.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/94c20ca2-e5d7-4c83-8778-37f7d7510bab) |
| 2 | pass | 100 | 5 | 9.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/d3fdd4b3-2392-42ef-b794-82807597726d) |
| 3 | pass | 100 | 5.5 | 8.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/51981839-3add-4d0a-a939-cf92c6ae7b83) |

## What was observed on a clean machine

Attempt 3:

- `Test 'map_transformation::translate::translator::tests::test_translate_by_vector' failed with HTTP 426 (Upgrade Required) from Overpass API`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
