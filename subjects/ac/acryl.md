# acryl

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/acryldev/acryl, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/acryl

## Pinned environment

- Project commit: `686f9fa7efda21dd2c4efe13746aa11e2918db7e`
- Test commit: `686f9fa7efda21dd2c4efe13746aa11e2918db7e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 13.7 to 32.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 14 | 13.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/36234310-e2e0-49fc-ad0b-092d66f20c50) |
| 2 | pass | 100 | 17 | 32.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/874128a3-5ea8-4b29-a324-1b3b810edcae) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js 18.19.1 installed but project requires ^22.19.0 or >=24.0.0`
- `Surface-parity test: 2 Loader rows only Web composes (allowlist gap)`

Attempt 2:

- 5 min: `TypeScript build: root build script (pnpm run build) missed intermediate dependencies , acryl-cli needs acryl-agent-control, which needs acryl-loopback-http and acryl-workspace built first; the sequential build order omitted these causing T`
- 5 min: `surface-parity.spec.ts: Web surface composes directory-picker-browse rows (anonymous hash IDs) that Desktop replaces with directory-picker-native; the PER_SURFACE_ANONYMOUS_PACKAGES allowlist only listed the -native variants`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
