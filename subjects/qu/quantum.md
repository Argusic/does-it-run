# Quantum

**Verdict: runs.** Argusic Score 95.8 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/rodyherrera/Quantum, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/quantum

## Pinned environment

- Project commit: `fe6f89fc24e5c68e10aad6e6c6307eaa5e3b09f6`
- Test commit: `fe6f89fc24e5c68e10aad6e6c6307eaa5e3b09f6`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 5.9 to 10.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 95 | 5.5 | 5.9 | 4 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/1269f841-6cce-4570-8f21-37d303fd9c79) |
| 2 | pass | 96.67 | 11 | 10.9 | 6 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/a474ddbf-323c-47c2-a655-e704f776934f) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `pnpm 12 blocked postinstall build scripts (esbuild etc.)`
- 3 min: `API test suite failed: role quantum does not exist and missing test database`
- 0.5 min: `api start failed on Config::MissingEnv DOMAIN/CLIENT_HOST`
- `4 of 45 API test files failed waiting for Request::ValidationFailed on oversized/empty body`

Attempt 2:

- 1 min: `Node.js 18.19.1 is below the required ^22.13.0`
- 1 min: `pnpm not installed globally (npm install failed due to EACCES)`
- 1 min: `pnpm blocked build scripts for cpu-features, esbuild, protobufjs, ssh2`
- 3 min: `No PostgreSQL available in container`
- 1 min: `Server refused to start without .env variables`
- `4 API tests fail due to missing validation constraints in contracts types`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
