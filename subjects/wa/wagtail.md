# wagtail

**Verdict: runs.** Argusic Score 93.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/wagtail/wagtail, licensed BSD-3-Clause, written in Python.

Evidence and recordings: https://argusic.com/subject/wagtail

## Pinned environment

- Project commit: `4080db429d1cd96ae3cb42e8a4ec713b630046d8`
- Test commit: `4080db429d1cd96ae3cb42e8a4ec713b630046d8`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 22.7 to 80.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 22.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/666c3708-1d3b-439e-a097-46566d95d588) |
| 2 | pass | 80 | 26 | 26.4 | 1 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/4d12914f-ed08-4c1d-ad18-ba06c3c73a7d) |
| 3 | pass | 100 | 3 | 80.6 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/d027a718-9c61-49fc-a1bf-c7b5b1263f6a) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js 18 does not meet the minimum requirement of >=24 required by package.json`

Attempt 2:

- 30 min: `TestWorkflowsCreateView.test_post fails: root_page.get_workflow() returns None after creating a WorkflowPage via form post`

Attempt 3:

- 1 min: `Node.js v18 available but project requires v24`
- 1 min: `Python externally-managed environment`
- `Webpack build failed with Node v18 (ESM import error)`
- 20 min: `CSS selectors (soup.select_one) cannot penetrate <template> elements in BeautifulSoup with html.parser`
- 25 min: `49 test failures in original run (7754 tests)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
