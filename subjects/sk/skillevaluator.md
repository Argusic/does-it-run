# SkillEvaluator

**Verdict: runs.** Argusic Score 92.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/NVIDIA/SkillEvaluator, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/skillevaluator

## Pinned environment

- Project commit: `4f3a9a61676c00e988fae0400e1b8bdfbc3154dd`
- Test commit: `4f3a9a61676c00e988fae0400e1b8bdfbc3154dd`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, run with mocked services, real run
- Valid runs: 3; wall time 56.4 to 87 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | timeout | none | n/a | 87 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/08b031a9-22e1-4b71-a3cc-2cc67fd09a29) |
| 2 | pass with mocks | 92 | 55 | 56.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/3b70f935-6dd5-4d7a-9a3e-1d560f28ccfc) |
| 3 | pass | 93.33 | 16 | 62.3 | 3 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/50fe9f4c-8b57-4d9e-990a-260ce64c0510) |

## What was observed on a clean machine

Attempt 3:

- 4 min: `6 tests in test_bedrock_model_probe_classifies_malformed_local_sso_token(s): botocore 1.45 changed error names from ParserError/UnauthorizedSSOTokenError to SSOTokenLoadError/LoginTokenLoadError`
- `test_harbor_secure_docker_environment.py: Docker not available , tests fail with 'trusted Docker client executable was not found'`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
