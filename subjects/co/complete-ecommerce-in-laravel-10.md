# Complete-Ecommerce-in-laravel-10

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Prajwal100/Complete-Ecommerce-in-laravel-10, licensed MIT, written in PHP.

Evidence and recordings: https://argusic.com/subject/complete-ecommerce-in-laravel-10

## Pinned environment

- Project commit: `f4d2f17686ef674aea95dc85ab206b2e20b9d580`
- Test commit: `f4d2f17686ef674aea95dc85ab206b2e20b9d580`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 1.7 to 2.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2.3 | 2.2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/4771a063-8db2-44b4-9978-eb03a4a29153) |
| 2 | pass | 100 | 8 | 1.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/366817ce-0ff7-4ac7-95a3-bf0129b8334e) |

## What was observed on a clean machine

Attempt 1:

- 1.5 min: `PHP not installed (required php8.3-cli, php8.3-mysql/sqlite/gd/mbstring/xml/curl/exif/zip)`
- 0.5 min: `Composer not installed`

Attempt 2:

- 1.5 min: `PHP not installed in container`
- 1 min: `Composer not installed in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
