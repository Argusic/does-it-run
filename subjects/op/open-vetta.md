# open-vetta

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/openvetta/open-vetta, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/open-vetta

## Pinned environment

- Project commit: `fa6c1df3a28d3a1d8c6906589aa6d01f7e192f90`
- Test commit: `fa6c1df3a28d3a1d8c6906589aa6d01f7e192f90`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 15 to 25.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 15 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/9d510f0d-9bc9-46f0-88bf-eecc65e1284a) |
| 2 | pass | 100 | 0.8 | 25.7 | 7 | 7 | standard | not yet reviewed | [run](https://argusic.com/run/46565647-ddd5-4903-9ce1-c9f5345608b7) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Bun runtime not pre-installed; Node.js 18.x instead of required 20+`
- `theme-ui: 2 E2E markdown-link tests fail due to require() of ESM unified module from CJS react-markdown`
- `Desktop tsc type-checking runs out of memory (773MB limit, ~2GB needed)`
- `Docs-site build fails: Next.js Turbopack loader fails on fumadocs-mdx ESM/CJS boundary`
- `Vite requires Node 22.12+ (we have 22.11.0) but builds still succeed for all 14 presets`

Attempt 2:

- 0.5 min: `Bun not installed in PATH`
- 0.3 min: `Vitest script run-vitest.mjs requires Node 20+, system has Node 18`
- 1.5 min: `Electron binary not downloaded (Bun hoisting doesn't trigger install.js)`
- 0.2 min: `Desktop tsc OOM with Node 18`
- `build:presets:prebuilt fails with Node 18 (import.meta.dirname) and content-creation plugin Vite build fails (@vetta/toolkit/versioned-config not found)`
- `docs-site check requires Node 20+ (Next.js)`
- `2 desktop test timeouts (command-spawner.remote.test.ts) need SSH daemon`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
