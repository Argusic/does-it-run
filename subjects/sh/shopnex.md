# shopnex

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/shopnex-ai/shopnex, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/shopnex

## Pinned environment

- Project commit: `4f791764dec7824dcc422d34bab1ff37ff35bd76`
- Test commit: `4f791764dec7824dcc422d34bab1ff37ff35bd76`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 16.8 to 66.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1 | 66.2 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/caf8a554-a23d-4c6f-ac65-b34cebc330ff) |
| 2 | pass | 100 | 1 | 16.8 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/6d17efcd-5bb2-448d-bdca-363dc7e6db6e) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `pnpm not found in PATH`
- 1 min: `Build scripts (esbuild, @swc/core, etc.) not executed`
- 5 min: `ReferenceError: File is not defined (Node 18 lacks File global)`
- 10 min: `Build killed by OOM during static page generation (8GB cgroup limit)`
- 2 min: `The build:generate step fails when chained with && after compile in the same script`

Attempt 2:

- 1 min: `pnpm not installed; installed pnpm@10.7.1 via npm --prefix`
- 2 min: `TypeScript error: implicit 'any' types in src/lib/checkout.ts:59:31 and :81:31 during build (strict mode)`
- 2 min: `Workspace packages (payload-sdk, analytics-plugin, etc.) not pre-built; no dist/ directories`
- `Build fails with 'ReferenceError: File is not defined' from undici during 'Collecting page data' for /api/[...slug]`
- `Admin route (/admin) fails at runtime with same 'File is not defined' ReferenceError in undici`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
