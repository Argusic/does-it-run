# MineContext

**Verdict: runs with mocks.** Argusic Score 88 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/volcengine/MineContext, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/minecontext

## Pinned environment

- Project commit: `171c7a9ea8091e326ddcf0f10718aa1b58c83c65`
- Test commit: `171c7a9ea8091e326ddcf0f10718aa1b58c83c65`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 3; wall time 7.4 to 17.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 16 | 17.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/c5b6e048-59a6-4502-86b2-e261f060278e) |
| 2 | fail | 80 | 7.5 | 13.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/745ba7af-89be-49ce-8859-683fb72fffde) |
| 3 | pass with mocks | 92 | 8 | 7.4 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/0b795409-7b56-41e6-8c3c-15a4332ece03) |

## What was observed on a clean machine

Attempt 1:

- 8 min: `Starlette 1.7.0 changed Jinja2Templates.TemplateResponse API signature to (request, name, context) but route files used the old (name, context) signature, causing TypeError: unhashable type: 'dict'`

Attempt 2:

- 2 min: `Starlette 1.10.0 changed TemplateResponse signature from (name, context) to (request, name, context=...), causing all HTML page routes to crash with 'unhashable type: dict'`

Attempt 3:

- 1 min: `Python 3.12 system is externally-managed - pip install -e . failed`
- 2 min: `Starlette 1.11.2 changed TemplateResponse signature: 'TemplateResponse(request, name, context=...)' instead of old 'TemplateResponse(name, context)' - broke all 11 template rendering calls`
- 2 min: `Node.js v18.19.1 is too old for Electron 37 (needs ^20.19.0) - 9 packages flagged`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
