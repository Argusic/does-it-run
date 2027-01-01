# hairline

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/lucasmarkes/hairline, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/hairline

## Pinned environment

- Project commit: `034f4bf9902c6adcf3cf39d82f85e6010cb4e094`
- Test commit: `034f4bf9902c6adcf3cf39d82f85e6010cb4e094`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 1.6 to 8.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 10 | 7.8 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/5c92923a-2f0f-4397-96fd-681a3801d0af) |
| 2 | pass | 100 | 12 | 8.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/904bc17f-da44-4d3a-9b7e-dcc3dfce86e2) |
| 3 | pass | 100 | 10 | 1.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/0c881e43-afc3-4900-af73-06f0b627ef3c) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Node.js v18 was available but project requires >=22. Installed nvm and Node 22.`
- 5 min: `Scripts used import.meta.dirname which is Node 21+; registry/build.mjs, registry/validate.mjs, scripts/og.mjs, scripts/consumers.mjs, scripts/changelog.mjs needed the fileURLToPath+dirname pattern.`
- 20 min: `Site build fails due to @tailwindcss/oxide native .node binary not resolving under pnpm's strict virtual store when loaded through Turbopack's sandboxed Node.js. Cannot install system packages (no root).`

Attempt 2:

- 2 min: `Container runs Node 18 but project requires Node >=22`
- 1 min: `Playwright config used channel:'chrome' requiring system Chrome at /opt/google/chrome/chrome`
- 4 min: `Browser tests timed out with 55 parallel workers in constrained container`

Attempt 3:

- 3 min: `Node.js version 18.19.1 below required >=22`
- 1 min: `pnpm not found in PATH`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
