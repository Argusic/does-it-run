# nothing-less

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/mpryor/nothing-less, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/nothing-less

## Pinned environment

- Project commit: `aa9901f6df9f6f116584a31a44961cf6482b4d3f`
- Test commit: `aa9901f6df9f6f116584a31a44961cf6482b4d3f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 6.8 to 11.2 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 4.2 | 11.2 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/77ba7233-63d9-4851-b09c-1e872efb2bf6) |
| 2 | pass | 100 | 0.5 | 6.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/6ec81e9c-6d16-42f2-9b04-0a32b760685a) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Python 3.12 installed but project requires 3.13+`
- 1 min: `zoneinfo database missing US/* timezones (US/Eastern, US/Pacific) , 2 test failures in test_type_detection.py`
- `1 perf test (stream_sort_100k) slightly over threshold: 4.396s vs 4.20s limit , minor timing regression on constrained hw`

Attempt 2:

- 5 min: `test_tz_utc_to_eastern and test_tz_abbreviation failed because _resolve_tz() mapped timezone abbreviations (EST/PST/MST/CST) and US/* names to deprecated IANA keys (US/Eastern, US/Pacific, US/Mountain, US/Central) that don't exist in zonein`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
