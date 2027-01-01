# nextra

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/shuding/nextra, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/nextra

## Pinned environment

- Project commit: `d6e80e1dd627b781429a6ee989b15ebba688c8ea`
- Test commit: `d6e80e1dd627b781429a6ee989b15ebba688c8ea`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 10.2 to 24.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 16.3 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/4686814f-f9ad-4015-8335-af141bdb84c8) |
| 2 | pass | 100 | 8 | 10.2 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/60779abd-0c71-41b3-adb9-3835c93da50a) |
| 3 | pass | 100 | 2 | 24.2 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/ea5afa1c-23e9-4a84-9b5c-89b38685222e) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `corepack was not available on Node v18.19.1, cannot enable via corepack enable`
- 1 min: `nextra DTS build failed with JS heap out of memory (Worker OOM)`
- 1 min: `3 vitest tests timed out at default 17000ms timeout`
- `snapshot mismatch in to-page-map test: new typesense/page.mdx file in docs/ example`

Attempt 2:

- 1 min: `pnpm not found , npm install -g failed with EACCES to /usr/local/lib/node_modules`
- 1 min: `JS heap OOM during nextra build (tsup DTS phase) with default heap`
- 1 min: `Snapshot test failed: new doc file app/docs/guide/search/typesense/page.mdx not in expected inline snapshot`

Attempt 3:

- 1 min: `pnpm was not available; Node 18.19.1 shipped without corepack`
- `nextra tsup build crashed with ERR_WORKER_OUT_OF_MEMORY (JS heap OOM, 512 MB default)`
- 1 min: `Snapshot mismatch in to-page-map.test.ts (nextra.site gained a new file: typesense/page.mdx)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
