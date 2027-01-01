# google-searchconsole

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/joshcarty/google-searchconsole, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/google-searchconsole

## Pinned environment

- Project commit: `9ab5a2651c3eb06d862d4b604babd84cbb7b48c0`
- Test commit: `9ab5a2651c3eb06d862d4b604babd84cbb7b48c0`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 2.2 to 7.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 1 | 7.3 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/d343e747-92e9-407a-96cf-f0284d1b2346) |
| 2 | pass with mocks | 92 | 0.1 | 2.2 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/311ceb06-7c32-4fbe-b036-3d1cea4084a1) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Externally-managed Python environment blocked system-wide pip install`
- 1 min: `ModuleNotFoundError: No module named 'dotenv'`
- 2 min: `Mock returned position field for googleNews search type causing TypeError in test`

Attempt 2:

- 5 min: `The test file (tests.py) requires real Google Search Console API credentials (OAuth2 tokens, service account key) and env vars SEARCHCONSOLE_CLIENT_CONFIG, SEARCHCONSOLE_CREDENTIALS, SEARCHCONSOLE_WEBPROPERTY_URI, SEARCHCONSOLE_SERVICE_ACCO`
- 1 min: `pip install fails in the system environment due to PEP 668 (externally-managed-environment) , the system Python does not allow direct pip installs.`
- 2 min: `Service account authentication test fails with 'Could not deserialize key data' because a fake private key string cannot be parsed by google.auth.crypt._cryptography_rsa.RSASigner.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
