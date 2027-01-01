# hQuery.php

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/duzun/hQuery.php, licensed MIT, written in PHP.

Evidence and recordings: https://argusic.com/subject/hquery-php

## Pinned environment

- Project commit: `50a9f211b47e778bd40660906466391104efed3b`
- Test commit: `50a9f211b47e778bd40660906466391104efed3b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.3 to 7.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 9 | 7.3 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/92276ea7-a6cc-40b4-beae-4b52ac42df4e) |
| 2 | pass | 100 | 10 | 2.3 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/ca113182-4de3-4079-9b4b-aec20a39162e) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `No PHP binary installed in container`
- 1 min: `SSL cert failure downloading composer installer via copy()`
- 2 min: `phpunit not in composer require-dev`

Attempt 2:

- 1 min: `PHP not installed in container`
- 1 min: `Composer not installed`
- 1 min: `phpunit/phpunit not in composer require-dev`
- 1 min: `Optional PSR-7 HTTP packages not installed (php-http/mock-client, php-http/discovery)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
