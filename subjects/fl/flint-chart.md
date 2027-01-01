# flint-chart

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/microsoft/flint-chart, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/flint-chart

## Pinned environment

- Project commit: `683d5de1ffd0c1a76001ca5aa044f297276d7734`
- Test commit: `683d5de1ffd0c1a76001ca5aa044f297276d7734`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 6.5 to 14 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 22 | 14 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/2478592b-a61d-4c80-97a1-e2dc089879a3) |
| 2 | pass | 100 | 8 | 8.4 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/e7d60045-e20b-49d1-8288-2a0987ce95ae) |
| 3 | pass | 100 | 6 | 6.5 | 3 | 3 | standard | reviewed on 2026-12-27 | [run](https://argusic.com/run/e902e8ea-6d2b-42fd-8ec8-aee0521b8b01) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `vitest@4.1.10 requires Node ^20 (module 'node:util' does not provide 'styleText')`
- 4 min: `tsup DTS worker runs out of memory with default 512MB heap on Node 18`
- 3 min: `vite@8 uses rolldown which requires Node 20+, blocks MCP UI build`
- 2 min: `vite-plugin-singlefile@2 depends on rolldown transitively via vite 8`

Attempt 2:

- 2 min: `tsup DTS worker OOM (ERR_WORKER_OUT_OF_MEMORY) during flint-js build`
- 2 min: `Vite 8/rolldown and vitest 4 require Node >=20; container has Node 18 (node:util.styleText missing)`
- 1 min: `vitest/rolldown: Cannot find module rolldown-binding.linux-x64-gnu.node (native binding not installed)`
- 2 min: `site build crashed in vite worker without heap flag`
- 1 min: `flint-js dist/index.cjs require("vega") throws ERR_REQUIRE_ESM (upstream packaging limitation)`
- `render_chart options.format=svg returns a PNG artifact, not SVG, in this build`

Attempt 3:

- 1 min: `vitest 4.x requires Node 20+ (node:util.styleText not in Node 18)`
- 1 min: `tsup --dts worker OOM on default heap size`
- 1 min: `@rolldown/binding-linux-x64-gnu native binding not installed by npm`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
