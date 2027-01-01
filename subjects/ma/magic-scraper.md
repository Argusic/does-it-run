# magic-scraper

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Abomination81/magic-scraper, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/magic-scraper

## Pinned environment

- Project commit: `8206d57c63ef3b7e45a15d1e35d990f7049a76a2`
- Test commit: `8206d57c63ef3b7e45a15d1e35d990f7049a76a2`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 2; wall time 20 to 87 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 20 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/090c3a78-a59f-4801-b381-5c94ae7ebde1) |
| 2 | timeout | none | n/a | 87 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/4f71e956-792d-427b-95d2-ea1e3a4c8e6a) |

## What was observed on a clean machine

Attempt 1:

- `2 test collection errors: test_compact_upgrades.py missing openpyxl, test_pdf_previews.py missing pymupdf (both optional extras)`
- `Multiple browser-dependent tests fail without Playwright/Chromium (access dialogs, tableau, visual, page rendering, delimited browser acquisition)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
