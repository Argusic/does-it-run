# Hermes3D

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/iamlukethedev/Hermes3D, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/hermes3d

## Pinned environment

- Project commit: `beb76292747b816ef317aa6f9a3992e0014f81d9`
- Test commit: `beb76292747b816ef317aa6f9a3992e0014f81d9`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 5.9 to 6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 6 | 5.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/0d2107ce-eccc-4413-9467-d4bb074fdd84) |
| 2 | pass with mocks | 92 | 9 | 6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/67b8842a-b5e4-4824-8be1-17959df162e0) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Node.js v18.19.1 too old for Next.js 16 and vitest 4`
- 1 min: `Server failed to bind to IPv6 ::1 (not available in container)`
- `1 pre-existing test failure in colorSemanticsGuard.test.ts (amber colors in GatewayConnectScreen.tsx not using semantic tokens)`

Attempt 2:

- 2 min: `vitest v4 requires Node >=20.19.0 but system had v18.19.1; v20.11.1 was downloaded and used for install/build but still incompatible with vitest; upgraded to v22.12.0`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
