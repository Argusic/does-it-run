# patent-disclosure-skill

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/handsomestWei/patent-disclosure-skill, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/patent-disclosure-skill

## Pinned environment

- Project commit: `1acef5c8bf950ec181d97ffeb4dba0497f642b18`
- Test commit: `1acef5c8bf950ec181d97ffeb4dba0497f642b18`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 3.8 to 14.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 4 | 5 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/5b8bf8f7-1a26-4834-b01b-b7437816b29b) |
| 2 | pass | 100 | 53 | 14.5 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/23c689a4-e776-4876-ac80-be494ba2ecc6) |
| 3 | pass | 100 | 8 | 3.8 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/b32ddb81-667f-404e-a4af-d96d8825f968) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `externally-managed-environment error on system pip install`
- 2 min: `playwright chromium browser not found on first probe`
- 1 min: `patent-map test failed due to floating-point PCA assertion without numpy; patent-oa tests couldn't collect without numpy`

Attempt 2:

- 4 min: `Externally managed Python environment prevented system-wide pip install`
- 18 min: `No system Chrome/Edge browser found for Playwright`
- 10 min: `Missing numpy broke patent-map PCA projection test`
- `CNIPA live search tests (9) timed out against real epub.cnipa.gov.cn`

Attempt 3:

- 1 min: `pip install failed: externally managed environment (PEP 668)`
- 1 min: `pytest module not found for running tests`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
