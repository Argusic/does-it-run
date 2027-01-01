# huginn

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/huginn/huginn, licensed MIT, written in Ruby.

Evidence and recordings: https://argusic.com/subject/huginn

## Pinned environment

- Project commit: `5658f26d4c176e3b6052dc0a6f400f5a45a6ec83`
- Test commit: `5658f26d4c176e3b6052dc0a6f400f5a45a6ec83`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 11 to 68.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 27 | 11 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/730f7920-64de-4d1e-a15d-6b237ca7f520) |
| 2 | pass | 100 | 62 | 68.2 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/09245a9d-2540-40ad-ad39-c4de58c93667) |
| 3 | pass | 100 | 65.8 | 65.7 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/19f98387-e657-4822-9685-400d7d3fed06) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `mysql2 native extension failed - no MySQL client headers`
- 1 min: `fontawesome CSS asset missing on home page`
- 1 min: `URL polyfill not found for JavaScriptAgent`

Attempt 2:

- 30 min: `No Ruby runtime available in container`
- 8 min: `mysql2 gem failed to build (no MySQL client dev headers)`
- 8 min: `No MySQL server available`
- 6 min: `Font Awesome CSS missing (npm deps not installed)`
- 2 min: `5 rspec failures: URL polyfill tmp/build/url-polyfill.js missing`

Attempt 3:

- 26 min: `No Ruby runtime available in container`
- 6 min: `No database server installed`
- 3 min: `mysql2 gem failed to compile - missing libmariadb headers and libraries`
- 11 min: `Feature specs (41 of 2047) fail due to Chrome/Selenium compatibility issues with JSON editor UI component`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
