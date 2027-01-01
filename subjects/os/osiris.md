# osiris

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/simplifaisoul/osiris, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/osiris

## Pinned environment

- Project commit: `954dbc9c39cfb8683e3ad99ee9da3947cb99d724`
- Test commit: `954dbc9c39cfb8683e3ad99ee9da3947cb99d724`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 5.1 to 75.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 8.2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/482f15b8-0b5a-4854-b643-e769db7b8b62) |
| 2 | pass | 100 | 31 | 75.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/2a9facd2-fff2-4f36-8ba0-7c35e2f2b230) |
| 3 | pass | 100 | 4 | 5.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/8797a173-a65f-4b61-bf7f-0732e220969b) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `PostCSS native binding @tailwindcss/oxide not found , npm failed to install the optional native binary for linux-x64-gnu`
- 5 min: `Build failed because Node.js 18.19.1 is too old for Next.js 16.3.4 (requires >=20.9.0)`

Attempt 2:

- 3 min: `Node.js 18.19.1 in container is below Next.js 16 minimum of Node 20.9.0; all bootstrap commands use the wrong runtime.`
- 18 min: `next start with output:standalone kills itself ~30s after startup via setup-exception-listeners.js unhandledRejection handler calling process.exit(1).`
- 5 min: `Standalone server.js defaults HOSTNAME to require('os').hostname() not 0.0.0.0, breaking external curl.`

Attempt 3:

- 2 min: `npm install did not fetch optional native binding @tailwindcss/oxide-linux-x64-gnu (known npm CJS optional-dep bug, tracked at https://github.com/npm/cli/issues/4828)`
- 1 min: `Node.js 18 too old for Next.js 16 (requires >=20.9.0)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
