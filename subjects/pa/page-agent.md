# page-agent

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/alibaba/page-agent, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/page-agent

## Pinned environment

- Project commit: `9eb6b6646500264d9034dd466a4270cb9fc1ef1e`
- Test commit: `9eb6b6646500264d9034dd466a4270cb9fc1ef1e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 3.6 to 26.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 26.9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/699336e8-647e-42eb-93dc-1f940b2db67b) |
| 2 | pass with mocks | 92 | 6 | 4.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/d7217b2c-327a-4f94-a959-134883d8782f) |
| 3 | pass | 100 | 5 | 3.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/4bfe075b-e538-4cff-81cb-21587d6d2418) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `Built-in Node v18.19.1 does not satisfy engine requirement ^22.22.1 || >=24`
- 2 min: `npm run build:libs runs 5 Vite builds concurrently; unplugin-dts with TS6 OOM-kills core process under 2GB RAM and hangs 22+ min per package`

Attempt 2:

- 3 min: `npm install failed with Node v18.19.1 (required v22+). SyntaxError from wxt importing 'node:util'.`

Attempt 3:

- 1 min: `Node.js v18.19.1 is incompatible (project requires ^22.22.1 || >=24)`
- 1 min: `npm 9.2.0 is incompatible (project requires >=11.6.3)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
