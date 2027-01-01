# brigade

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/spinabot/brigade, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/brigade

## Pinned environment

- Project commit: `4c2a18fba9a7224fbddd07557ad3933866f60495`
- Test commit: `4c2a18fba9a7224fbddd07557ad3933866f60495`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 16.5 to 46.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 46.7 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/064473dd-3e86-4e0c-86b2-21203a03340f) |
| 2 | pass | 100 | 6 | 39.5 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/7bb66a84-d892-4411-8d7a-4317c9290b8f) |
| 3 | pass | 100 | 30 | 16.5 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/70ea5a34-026e-44ba-b3ee-b96e14a66c6c) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `System Node.js v18.19.1 , Brigade requires >=22.12`
- 0.5 min: `TypeScript compiler heap OOM (1GB default) during npm run build and npm test typecheck step`
- `MCP e2e test (mcp-cmd.e2e.test.ts) spawnSync ETIMEDOUT , the test spawns a child node process with tsx which hangs without a configured provider/model`

Attempt 2:

- 2 min: `Node v18.19.1 below required v22.12 , installed nvm and Node v22.12`
- `Pi SDK deps (@earendil-works/* 0.79.9) require Node >=22.19 but only 22.12 available , caused engine warnings but did not block install/build/test`
- 3 min: `2 tests failed in org-tool.test.ts (format expected 'image' got 'columns') , playwright-core failed to launch Chromium because browsers not installed for project's playwright-core v1.62.1`

Attempt 3:

- 10 min: `System Node 18.19.1 is below the required >=22.12; npm install failed (baileys engine-requirements: 'requires Node.js 20+')`
- 15 min: `2 org-tool.test.ts image-render tests failed (got format 'columns' instead of 'image') because playwright-core could not launch a browser (no system Chrome, no bundled Chromium)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
