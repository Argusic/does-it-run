# Laravel-Crawler-Detect

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/JayBizzle/Laravel-Crawler-Detect, licensed MIT, written in PHP.

Evidence and recordings: https://argusic.com/subject/laravel-crawler-detect

## Pinned environment

- Project commit: `ec1dfaea645a30c6b462702b7b9a2b1e933537d3`
- Test commit: `ec1dfaea645a30c6b462702b7b9a2b1e933537d3`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4 to 4.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f5941f2c-f040-43bf-b3af-df4fe06a8f20) |
| 2 | pass | 100 | 3 | 4.2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/2d324eb5-03a5-4b4e-b4f9-600f1e4c3cb6) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `PHP 8.1+ not found in container; no apt or sudo access`
- 1 min: `4 of 9 PHPUnit tests failed due to fixture version mismatch (test used master-branch data files vs installed library v1.4.3)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
