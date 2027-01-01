# kosty

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/kosty-cloud/kosty, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/kosty

## Pinned environment

- Project commit: `f3076558cae7e0d119c4128701e2aa1cad3335a5`
- Test commit: `f3076558cae7e0d119c4128701e2aa1cad3335a5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 6.4 to 10.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 2 | 10.2 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/edc7e87a-3cd0-472f-92e1-fb434efefa48) |
| 2 | pass with mocks | 92 | 1 | 6.4 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/d28b16d9-62d6-4924-9681-57e45075de2e) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `System pip blocked by PEP 668 (externally-managed-environment)`
- 1 min: `moto server mode missing flask (moto[pickle,s3] without [server])`
- 4 min: `kosty iam check-root-access-keys crashed with TypeError: unexpected keyword argument 'org_admin_account_id' (signature missing common options)`
- 5 min: `kosty lb check-no-healthy-targets crashed with TypeError: unexpected keyword argument 'max_workers'/'config_manager'`

Attempt 2:

- 0.5 min: `PEP 668 externally-managed-environment error prevented system-wide pip install`
- 0.5 min: `S3 audit logs warning about NoSuchBucketEncryption exception class in moto (botocore version quirk)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
