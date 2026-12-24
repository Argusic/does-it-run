# crawler

**Verdict: runs.** Argusic Score 98 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/crwlrsoft/crawler, licensed MIT, written in PHP.

Evidence and recordings: https://argusic.com/run/fd6ca519-31e7-4f14-8501-059d37300755

## Pinned environment

- Project commit: `11e0f5f00f2a94d4cb1653c6358aa9b92798c039`
- Test commit: `11e0f5f00f2a94d4cb1653c6358aa9b92798c039`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 20.3 to 26.6 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 25 | 26.6 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/fd6ca519-31e7-4f14-8501-059d37300755) |
| 2 | pass | 96 | 5.2 | 20.3 | 5 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/f9fe5417-d007-44c6-bf4b-73d4755574f8) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `PHP and Composer not installed in container`
- 5 min: `Chrome binary missing for headless browser tests`
- 4 min: `short_open_tag=On in static PHP build causes <?xml in test server PHP files to be parsed as code`
- 1 min: `Integration test server not ready after 100ms sleep`
- 4 min: `2 headless-browser-proxy integration tests fail - PHP built-in server cannot act as a real HTTP proxy for Chrome`

Attempt 2:

- 2 min: `No PHP or Composer installed in container`
- 3 min: `Chrome/Chromium binary not found - HeadlessBrowserLoaderHelperTest test 'uses the correct executable' fails trying to AutoDiscover chrome`
- 1 min: `Integration test server includes RSS XML files as PHP causing parse error on <?xml short tag`
- `Integration proxying test 'can also use a proxy when using the headless browser' fails - PHP built-in server cannot act as Chrome HTTP CONNECT proxy`
- `php84 group test fails on PHP 8.1: Dom\HTMLDocument class requires PHP 8.4+`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
