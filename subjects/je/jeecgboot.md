# JeecgBoot

**Verdict: runs.** Argusic Score 93.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/jeecgboot/JeecgBoot, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/jeecgboot

## Pinned environment

- Project commit: `87d7f938d47d2585618bcfc5a31d125801cbff27`
- Test commit: `87d7f938d47d2585618bcfc5a31d125801cbff27`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 7.1 to 55.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 54 | 55.4 | 8 | 8 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/ad243ee1-5d10-4447-ad47-fc7b77e4c6d0) |
| 2 | pass | 100 | 60 | 49.7 | 7 | 7 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/976cfe1c-7d2f-4b76-8e91-51cf3f9e9ac5) |
| 3 | pass with mocks | 80 | 8 | 7.1 | 5 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/4bfe2f6b-64ae-4af0-b65d-1e2da052ec9c) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `No Java JDK installed in container`
- 1 min: `No Maven installed in container`
- 1 min: `No pnpm available`
- 2 min: `pnpm lockfile had stale npmmirror tarball URLs causing policy rejection`
- 3 min: `pnpm 12 requires allowBuilds config in pnpm-workspace.yaml for postinstall scripts`
- 2 min: `Node.js 18.19.1 lacks 'styleText' export from node:util needed by Vite 8 / rolldown`
- 1 min: `Maven could not resolve jeecg private repo (maven.jeecg.com) artifacts`
- `3 of 70 backend tests failed due to DNS resolution failure (hostname could not be resolved) in isolated container`

Attempt 2:

- 5 min: `Node.js 18 insufficient for Vite 8 / Node.js 20+ required`
- 2 min: `pnpm 12 incompatible with lockfile; required pnpm 9`
- 1 min: `jest-environment-jsdom missing (Jest 28+ change)`
- 5 min: `Java/Maven not pre-installed in container`
- 1 min: `Maven download URL 404`
- 1 min: `3 DnsResolution failures in SsrfFileTypeFilterTest (container has no DNS for cdn.example.com)`
- 1 min: `18 system-start tests fail: ApplicationContext needs MySQL+Redis containers`

Attempt 3:

- 1 min: `System JDK version is 18 but project requires Node.js >=20; installed node-v22.24.0 binary`
- 3 min: `pnpm 12 lockfile had npmmirror.com URLs that mismatched npmjs registry; engine warnings for 43 packages`
- `No JDK 17+ available in container; backend (Spring Boot) cannot compile or run`
- `MySQL and Redis not available; backend requires both at runtime`
- `Backend Java tests cannot execute without JDK/Maven/MySQL/Redis`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
