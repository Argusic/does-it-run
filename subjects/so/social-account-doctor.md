# social-account-doctor

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/JuneYaooo/social-account-doctor, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/social-account-doctor

## Pinned environment

- Project commit: `2438d5ae7c8e7d876ac89b5e621980fa50a5e0dd`
- Test commit: `2438d5ae7c8e7d876ac89b5e621980fa50a5e0dd`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 2.4 to 6.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 7 | 6.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/052759c9-1033-4896-9033-e8953a7bd297) |
| 2 | pass | 100 | 8 | 2.4 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/9a5a22bd-5402-4728-9ad8-e1d4c18e691e) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `requests package missing from requirements.txt but required by analyze_image.py and ocr_screenshot.py`

Attempt 2:

- 3 min: `Missing 'requests' dependency in requirements.txt , scripts/analyze_image.py, analyze_video.py, ocr_screenshot.py all import requests.post() but it was absent from requirements.txt`
- 2 min: `TikHub cache tests failed because _client_with_fake_request helper didn't pass api_key, causing TikhubClient.__init__ to invoke load_api_key() which raised TikhubError('missing TIKHUB_API_KEY')`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
