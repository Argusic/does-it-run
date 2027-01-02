# aider

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Aider-AI/aider, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/aider

## Pinned environment

- Project commit: `5dc9490bb35f9729ef2c95d00a19ccd30c26339c`
- Test commit: `5dc9490bb35f9729ef2c95d00a19ccd30c26339c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 57.6 to 57.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 57.6 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/09686a83-3ef0-4c46-ba38-fa43faa8eef0) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `pip install failed: externally-managed-environment (PEP 668)`
- 3 min: `5 voice tests failed: PortAudio library not found (SoundDeviceError)`
- 3 min: `7 exceptions tests failed: litellm 1.82.3 has no PermissionDeniedError attribute`
- 2 min: `3 basic tests failed due to NO_COLOR=1 and OPENROUTER_API_KEY env vars interfering`
- 1 min: `test_scrape_actual_url_with_playwright failed: example.com content changed`
- 2 min: `test_scrape_self_signed_ssl flaky: external site unreachable`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
