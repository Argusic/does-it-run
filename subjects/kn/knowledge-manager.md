# knowledge-manager

**Verdict: runs.** Argusic Score 92.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/treylom/knowledge-manager, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/knowledge-manager

## Pinned environment

- Project commit: `c8a5073633bfcfa22dcaa7bd800c0d9c250e146d`
- Test commit: `c8a5073633bfcfa22dcaa7bd800c0d9c250e146d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 13.8 to 25.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 85.33 | 24 | 25.1 | 3 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/81ae0c53-586d-401b-a94d-6a709bc74c0a) |
| 2 | pass | 100 | 8 | 13.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/31c9eddc-0fdf-4f6f-907b-49fcf11df445) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `pip install pytest pyyaml failed: externally-managed-environment (PEP 668)`
- 1 min: `configure-vault-paths.sh --dry-run: 'km-config.json not found'`
- 2 min: `zsh-gated CI tests skipped: zsh not installed and no root/sudo available`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
