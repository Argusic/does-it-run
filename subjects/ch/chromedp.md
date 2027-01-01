# chromedp

**Verdict: runs.** Argusic Score 95.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/chromedp/chromedp, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/chromedp

## Pinned environment

- Project commit: `166af206b915d60dbe77ab32bb4ec74890ce077a`
- Test commit: `166af206b915d60dbe77ab32bb4ec74890ce077a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 10.3 to 45.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 4.5 | 10.3 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/894283de-7413-4724-bf30-f9e047fd4f4b) |
| 2 | pass | 95 | 25 | 45.6 | 4 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/80b0cc57-d24c-4fea-b84b-47db1e72b57f) |
| 3 | pass | 100 | 15 | 15.5 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/dff27e8c-51a5-4c1d-8a9c-aeb702a11e92) |

## What was observed on a clean machine

Attempt 1:

- `No Chrome browser or headless-shell available in container. Full test suite skipped.`

Attempt 2:

- 2 min: `Go compiler not installed in container`
- 3 min: `No Chrome browser available`
- 15 min: `Chromium headless-shell from chromium-browser-snapshots missing icudtl.dat and cannot start`
- `TestDragAndDropScrolls fails pre-existing with 'the nodes of the drag are not in the viewport at the same time'`

Attempt 3:

- 1 min: `Go 1.27.5 not installed`
- 1 min: `Chrome/headless-shell not installed`
- 3 min: `TestGracefulBrowserShutdown: chrome failed to start (no sandbox)`
- 2 min: `TestWithKeepOpen/ExampleWebSocket: chrome failed to start (no sandbox)`
- 6 min: `TestExposeFuncFailureCleanup: expected no private name in the page`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
