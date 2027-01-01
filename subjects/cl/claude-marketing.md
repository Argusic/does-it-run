# claude-marketing

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/thatrebeccarae/claude-marketing, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/claude-marketing

## Pinned environment

- Project commit: `a8a63ec1341f05ec9c1e9cb52b4edeb14e3bdcba`
- Test commit: `a8a63ec1341f05ec9c1e9cb52b4edeb14e3bdcba`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 2.6 to 3.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 12 | 2.6 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/8ac0f0c0-927c-4d23-9b02-84fecf9d5f58) |
| 2 | pass with mocks | 92 | 8 | 3.2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/64ac764a-b69e-4163-b560-a495c403a665) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `jsonschema not installed - needed by GA4 monitor validation scripts`
- 1 min: `externally-managed-environment blocked system pip install`
- 1 min: `klaviyo-analyst/scripts needed klaviyo-api (not just klaviyo)`
- 1 min: `looker-studio/scripts needed gspread and PyYAML`
- 1 min: `2 of 14 JS files fail node -c syntax check due to top-level await (n8n runtime feature, not a bug)`

Attempt 2:

- 2 min: `pip install blocked by PEP 668 environment policy`
- 1 min: `jsonschema not installed when running GA4 agent validation scripts`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
