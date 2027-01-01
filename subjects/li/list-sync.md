# list-sync

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Woahai321/list-sync, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/list-sync

## Pinned environment

- Project commit: `b635a833e1bb59ea51a2817bbc6d54b40ab97666`
- Test commit: `b635a833e1bb59ea51a2817bbc6d54b40ab97666`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 9.8 to 11.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 10 | 11.3 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/3907296a-8bf8-4bdd-b5fd-c0ffab02480f) |
| 2 | pass | 100 | 10 | 9.8 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/11831079-e3dd-4872-a3bd-cc53f4a10b62) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Docker not available in container`
- 1 min: `System pip blocked by externally-managed-environment (PEP 668)`
- 2 min: `Node v18.19 too old for Nuxt 3.17 (needs ^20.19.0 || ^22.12.0 || >=23)`
- 2 min: `Chrome/Chromium not installed - Selenium init fails in core sync engine`
- 1 min: `Dependency version conflicts: requests 2.34.2->2.31.0, psutil 7.2.2->5.9.6 due to api_requirements.txt pins`

Attempt 2:

- 1 min: `Python externally-managed-environment blocks pip install`
- `sqlite3 unable to open database file`
- 3 min: `Nuxt requires Node 20 but system has Node 18 (styleText from node:util missing)`
- 2 min: `npm install failed with 'Cannot read properties of null (reading edgesOut)'`
- 1 min: `Nuxt build failed to resolve pinia import`
- 1 min: `SeleniumBase undetected Chrome raised 'Chrome not found'`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
