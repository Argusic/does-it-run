# astron-agent

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/iflytek/astron-agent, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/astron-agent

## Pinned environment

- Project commit: `b4f8ed57460cbfb32016a4afd3fd7212987d33c3`
- Test commit: `b4f8ed57460cbfb32016a4afd3fd7212987d33c3`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 13.8 to 23 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 13 | 13.8 | 8 | 8 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/e75a9154-7d0f-4722-a310-b76054526296) |
| 2 | pass | 100 | 25 | 23 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/3f499bd5-7f04-41a6-812a-3d51f206a5c2) |
| 3 | pass | 100 | 14 | 14.9 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/150c77fa-a713-407f-90b6-befb6867ff0b) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `npm peer dependency conflict with react-json-view requiring React 17`
- 0.5 min: `Python externally-managed environment blocks pip install`
- 2 min: `Agent pyproject.toml flat-layout confuses setuptools discovery`
- 3 min: `Frontend Vite build runs out of heap memory (JS OOM)`
- 0.5 min: `Missing jsonschema dependency in common/.venv`
- 1 min: `Missing snowflake-id dependency in common/venv (vs .venv)`
- 2 min: `Missing botocore in common/.venv (not listed in pyproject.toml deps)`
- 1 min: `common module tests need PYTHONPATH to resolve 'common.*' imports`

Attempt 2:

- `Frontend Vite build hangs during module transformation (1300+ modules) in resource-constrained container`
- `Cannot build console/backend (Java Spring Boot) - Java 21/Maven not installed`
- `Cannot build core/tenant (Go service) - Go not installed`
- `Cannot run docker-compose deployment - Docker not available`
- 3 min: `OpenTelemetry protobuf version conflict between opentelemetry-proto (needs >=5.0) and googleapis-common-protos/grpc-google-iam-v1 (needs >=3.19.5,<5)`

Attempt 3:

- 1 min: `npm install failed due to react-json-view peer dependency conflict with React 18`
- 3 min: `snowflake package resolution conflict: pyproject.toml specified 'snowflake>=1.8.0' which resolved to SnowflakeDB connector (1.15.0) instead of the snowflake-id package that provides SnowflakeGenerator`
- 1 min: `Missing boto3/botocore dependencies in common module pyproject.toml despite code importing them`
- `Java/Maven not available in container - console/backend cannot be built or tested`
- `Go not available in container - core/tenant service cannot be built or tested`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
