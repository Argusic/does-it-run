# Pepperminty-Wiki

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/sbrl/Pepperminty-Wiki, licensed MPL-2.0, written in PHP.

Evidence and recordings: https://argusic.com/subject/pepperminty-wiki

## Pinned environment

- Project commit: `7c5062727234e8101e2de19dda995efc0b185d1b`
- Test commit: `7c5062727234e8101e2de19dda995efc0b185d1b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 9.9 to 18.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 9.9 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/c1829170-a5e5-430d-a92f-d9459e4f0ea8) |
| 2 | pass | 100 | 18 | 18.6 | 7 | 7 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/2de3b004-1b3e-4dab-9e5c-d9ad175a520a) |

## What was observed on a clean machine

Attempt 1:

- 4 min: `php binary and composer missing from container; npm deps only`
- 4 min: `PHP 8.3 E_DEPRECATED from ${ex_error} string interpolation printed into response body, breaking header()/http_response_code() output on CLI and web; firstrun/CLI output polluted`
- 2 min: `php -S dev server backgrounded by a normal shell exited after first request`
- `php index.php exec version exits 1 (upstream behavior: version is a shell command whose return value is swallowed by the exec dispatch)`
- `php index.php and php index.php exec help on a fresh dir are swallowed by the firstrun 307 redirect until firstrun_complete is set`

Attempt 2:

- 3 min: `PHP not installed in container`
- 2 min: `Composer dependency luminous/luminous not installed`
- 2 min: `PHP 8.4 deprecation warnings in core/05-functions.php (implicitly nullable parameters)`
- 1 min: `PHP 8.4 deprecation warnings in core/07-unpack.php (${var} syntax)`
- 3 min: `PHP 8.4 deprecation warnings in Parsedown library files (downloaded from URLs during build)`
- 3 min: `Consistency check in core/30-consistency.php redirected all POST requests before save handler could process them`
- 2 min: `peppermint.json needed manual creation with correct password hash and settings`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
