# PhpMetrics

**Verdict: runs.** Argusic Score 54 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/phpmetrics/PhpMetrics, licensed MIT, written in PHP.

Evidence and recordings: https://argusic.com/subject/phpmetrics

## Pinned environment

- Project commit: `466ae9825a63fd86864dc034b347f26bd852417f`
- Test commit: `466ae9825a63fd86864dc034b347f26bd852417f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 2; wall time 1.4 to 6.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 88 | 5 | 6.5 | 5 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/190f2e9b-8446-4aec-98a0-f0b86270ffc6) |
| 2 | fail | 20 | n/a | 1.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/eb6798cf-da14-4224-9b36-e13baa308c2d) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `PHP interpreter not found in container; needed for composer install and PHPUnit test suite`
- 0.3 min: `Composer not found in container; needed for dependency installation`
- `Standalone binary emits ~25 deprecation warnings from bundled nikic/php-parser about nullable parameter types`
- `Standalone binary emits 4 deprecation warnings about dynamic property creation in bundled code`
- `favicon.ico missing in binary's bundled template path, causing a PHP warning during HTML report generation`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
