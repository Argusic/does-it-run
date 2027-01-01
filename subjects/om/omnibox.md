# omnibox

**Verdict: runs with mocks.** Argusic Score 83.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/import-ai/omnibox, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/omnibox

## Pinned environment

- Project commit: `3cf6a6a3116e09cd4634ca4a9a1eee2417e29802`
- Test commit: `3cf6a6a3116e09cd4634ca4a9a1eee2417e29802`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 33.2 to 40.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 75.33 | 35 | 33.2 | 6 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/1863638e-e001-4f8f-a8f7-531414b4bb53) |
| 2 | pass with mocks | 92 | 18 | 40.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/8c361d8f-d501-4020-92b2-cc081a1cb93b) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Node 18 lacks global File required by undici v7 (used via ProxyAgent in wechat-js-sdk.service)`
- 5 min: `performance.now is read-only in Node 18, breaking jest.spyOn(performance, 'now') in answer-timing-session.spec`
- 5 min: `Array.toSorted() does not exist in Node 18 , present in Node 22+ but absent here`
- 2 min: `Worker.__init__() missing 'functions' and 'heartbeat_reporter' args in 3 wizard test files`
- 3 min: `Wizard test resources (tests/omnibox_wizard/resources/*) missing from submodule checkout , not tracked in git history of the pinned commit`

Attempt 2:

- 25 min: `Backend unit tests OOM in container (~8GB limit)`
- 5 min: `Wizard test resources missing: tests/omnibox_wizard/resources/files/resources/db.json not found in git checkout`
- 5 min: `Web frontend build OOM (Vite/Rollup)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
