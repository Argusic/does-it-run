# lunarr-go

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/lunarr-app/lunarr-go, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/lunarr-go

## Pinned environment

- Project commit: `af35226b6a86b9cda3faf75e7a26b49147ed2ed0`
- Test commit: `af35226b6a86b9cda3faf75e7a26b49147ed2ed0`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 7.2 to 16.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 6 | 7.2 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/06b14411-fdfc-4d23-8dd7-edb55078bfd5) |
| 2 | pass | 100 | 16.3 | 16.5 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/b21f0694-7346-401a-b942-4c881c30840e) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Bun not installed in container`
- 1 min: `Node.js 18 lacks styleText export from node:util needed by rolldown`
- `bun not on PATH for npm test script`

Attempt 2:

- 1 min: `svelte-kit sync fails via npm script (Node 18 lacks styleText in node:util)`
- 3 min: `Bun v1.4.5 crashes on ssh2 NAPI native module (unsupported uv_gettimeofday)`
- 5 min: `Vite 8 / rolldown native binding segfaults during SSR build on this system`
- 3 min: `Node 22 segfaults loading ssh2 native module at runtime (different from Bun crash)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
