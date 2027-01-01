# fintunes

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/leinelissen/fintunes, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/fintunes

## Pinned environment

- Project commit: `13f25aca597bce0b04d0ed4e6292050cb680bae7`
- Test commit: `13f25aca597bce0b04d0ed4e6292050cb680bae7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4.5 to 7.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 7.9 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/b0015287-09d6-4073-be88-482a8611a3b2) |
| 2 | pass | 100 | 5 | 4.5 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/74186f64-b4ac-46df-b354-bde40be7c8d0) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `pnpm not in PATH`
- 1 min: `pnpm approve-builds needs interactive terminal`
- 2 min: `Jest test suite failed with ESM import syntax`
- 2 min: `Node.js v18 too old (requires >=20.19.4)`

Attempt 2:

- 1 min: `pnpm blocked postinstall scripts for @sentry/cli and @shopify/react-native-skia`
- 4 min: `Jest setupFiles from react-native preset uses ESM syntax not parseable in Node 18`
- 1 min: `Metro bundler requires Node 20+ due to Array.toReversed() usage`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
