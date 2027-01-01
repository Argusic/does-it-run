# loomix

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/haaarshsingh/loomix, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/loomix

## Pinned environment

- Project commit: `8ec600923b149e8861a7796cd6d4012ce1289c9c`
- Test commit: `8ec600923b149e8861a7796cd6d4012ce1289c9c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3.9 to 5.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 3.9 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/829f604e-6177-466d-84b4-6c0e35e3ce22) |
| 2 | pass | 100 | 11 | 5.6 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/a81f1e15-e287-46f5-a70e-dd79c6329b63) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `System Node.js is v18.19.1 but next build requires >=20.9.0`
- 1 min: `bun not installed and unzip system package missing, so bun.sh installer failed`

Attempt 2:

- 2 min: `Project uses Bun package manager (bun@1.3.6) but Bun is not available in the container and can't be installed (needs unzip, which requires root)`
- 2 min: `pnpm installed but failed on 'workspace:*' conversion - child packages used bare '*' instead of 'workspace:*' for @repo/* references`
- 1 min: `pnpm's default build-script approval blocks esbuild and sharp native builds`
- 2 min: `pnpm's optional-dependency resolution fails to install @tailwindcss/oxide-linux-x64-gnu native binary, causing Turbopack build failure`
- 2 min: `Node.js 18.19.1 is too old for Next.js 16 (requires >=20.9.0)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
