# algoliasearch-client-go

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/algolia/algoliasearch-client-go, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/algoliasearch-client-go

## Pinned environment

- Project commit: `455183466ec4843a4bc3df930c51374c3b558dee`
- Test commit: `455183466ec4843a4bc3df930c51374c3b558dee`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 4.1 to 5.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 2.1 | 4.1 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/81a2ae52-49b0-4274-a8dd-7636c9f701a8) |
| 2 | pass with mocks | 92 | 12 | 5.6 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/71b9bd69-1a35-41cc-af2f-6370fa15a230) |

## What was observed on a clean machine

Attempt 1:

- 1.2 min: `Go 1.21 not installed in container`
- 0.5 min: `TestQueryParameterToString/map_with_special_chars: url.QueryEscape of json.Marshal output escapes & to \u0026 instead of %26`
- 0.4 min: `TestStructToMap/already_a_map: JSON round-trip converts int to float64, making DeepEqual fail against expected map with int values`

Attempt 2:

- 4 min: `Go compiler not installed in container`
- 4 min: `Test failure: QueryParameterToString/map_with_special_chars - json.Marshal HTML-escaped & to \u0026 causing URL-encode mismatch`
- 2 min: `Test failure: TestStructToMap/already_a_map - expected int(1) but JSON round-trip produces float64(1)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
