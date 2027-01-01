# aci

**Verdict: runs with mocks.** Argusic Score 90.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/aipotheosis-labs/aci, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/aci

## Pinned environment

- Project commit: `3e4a82fa5fd22f1165af2b39fa3de2b0f031242e`
- Test commit: `3e4a82fa5fd22f1165af2b39fa3de2b0f031242e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 3; wall time 10.3 to 37.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 8 | 37.2 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/de9b7d61-248b-48b4-a990-3b619e3cdcfe) |
| 2 | pass with mocks | 92 | 13 | 14 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/9f4330ab-b26b-4d60-8855-48a081002ad8) |
| 3 | pass with mocks | 88 | 35 | 10.3 | 5 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/4982811b-da0d-40b6-98df-72c21390de76) |

## What was observed on a clean machine

Attempt 1:

- 8 min: `PostgreSQL+pgvector not pre-installed`
- 5 min: `test-db hostname not resolvable without Docker`
- 5 min: `Propelauth mock server required for auth`
- 5 min: `AWS KMS not available without Docker/LocalStack`

Attempt 2:

- 13 min: `PostgreSQL with pgvector extension is not available in this container , no docker, no postgres binaries, no root to apt install.`
- `Frontend npm run build ran out of memory (OOM during Next.js production build).`
- `Backend server startup fails without LocalStack , check_dependencies() calls check_aws_kms_dependency() which needs a running AWS KMS mock.`

Attempt 3:

- 3 min: `Frontend npm run build ran out of memory (Node.js default heap ~2GB)`
- 3 min: `Backend server import failed due to missing environment variables`
- 5 min: `Backend server requires PropelAuth endpoint for auth module initialization`
- 5 min: `Backend server requires AWS KMS (LocalStack) for encryption module`
- `Backend server requires PostgreSQL with pgvector extension (via Docker)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
