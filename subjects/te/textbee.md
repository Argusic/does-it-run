# textbee

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/textbee/textbee, licensed AGPL-3.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/textbee

## Pinned environment

- Project commit: `454e59e4d059a6d25d385ce292be3b2a799ee7bb`
- Test commit: `454e59e4d059a6d25d385ce292be3b2a799ee7bb`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 23.6 to 24.1 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 10 | 24.1 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/a18a6ffc-560b-417a-808a-3bd8db876bf2) |
| 2 | pass | 100 | 20 | 23.6 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/b7473d9c-43e2-479b-b4a5-3754e3d68ed0) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `pnpm binary not in PATH`
- 5 min: `API billing webhook tests fail: globalThis.crypto.subtle undefined in ts-jest (polar-sdk v1.0.0 requires Node>=22)`
- 3 min: `Web postcss tailwindcss native binding missing (requires Node>=20)`
- 1 min: `Next.js web build requires Node>=20.9.0 (system has 18.19.1)`
- 1 min: `API NestJS build does not copy mail template assets to dist`

Attempt 2:

- 10 min: `Polar SDK v1.0.0 webhook signature verification uses globalThis.crypto.subtle which is not available as an own property in Jest's vm context (Node 18), causing 2 tests to fail with 'Cannot read properties of undefined (reading 'subtle')'`
- 5 min: `Web project tests fail because @tailwindcss/oxide requires native binary @tailwindcss/oxide-linux-x64-gnu which is an optional dependency not auto-installed by pnpm`
- `Next.js 16 requires Node >=20.9.0 but container has Node 18.19.1, so 'pnpm build' fails`
- 3 min: `PostCSS/Tailwind native module lightningcss-linux-x64-gnu not hoisted by pnpm strict mode, causing Vite to fail loading PostCSS config`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
