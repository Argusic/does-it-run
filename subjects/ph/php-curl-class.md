# php-curl-class

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/php-curl-class/php-curl-class, licensed Unlicense, written in PHP.

Evidence and recordings: https://argusic.com/subject/php-curl-class

## Pinned environment

- Project commit: `5b353d51f13368c5039143c4c355b83e29343d60`
- Test commit: `5b353d51f13368c5039143c4c355b83e29343d60`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 31.9 to 73.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1 | 43.1 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/08ef042e-bb1e-4cf3-88e8-60ffaf27d4d0) |
| 2 | pass | 100 | 3 | 73.9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/7800efc7-1535-47c4-a839-2e9744cd1414) |
| 3 | pass | 100 | 8 | 31.9 | 2 | 2 | standard | reviewed on 2026-12-29 | [run](https://argusic.com/run/9c14b142-77d3-455e-9f2d-4c7e50302f5f) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `PHP runtime not found in container`
- 1 min: `Composer not found`
- 35 min: `4 test failures: CURLPROTO_ALL/CURLAUTH_ANY bitmask constants changed from negative to positive in PHP 8.5 curl`

Attempt 2:

- 5 min: `PHP not pre-installed in container (no apt install possible without root)`
- 70 min: `Test suite has 264 tests but ~145 fail on full run due to PHP built-in dev server dying under sustained 15-minute load in this container environment`

Attempt 3:

- 2 min: `PHP not installed in container (no root for apt)`
- 10 min: `composer install succeeded but 4 test failures due to CURLPROTO_ALL/CURLAUTH_ANY now being 64-bit positive values (4294967295/4294967023) instead of 32-bit negative (-1/-17)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
