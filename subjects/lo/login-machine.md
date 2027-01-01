# login-machine

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/RichardHruby/login-machine, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/login-machine

## Pinned environment

- Project commit: `e1da92965029ce23bfc372f4483ed7c55ba84736`
- Test commit: `e1da92965029ce23bfc372f4483ed7c55ba84736`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 8.9 to 16.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 17 | 16.8 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/511e82de-0d55-47b8-9199-d5c298d502f8) |
| 2 | pass with mocks | 92 | 8 | 8.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/99e9e721-149c-479e-9d60-bc2fd5d3bb47) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Next.js 16 requires Node.js >=20.9.0, but only Node.js v18.19.1 was available`
- 4 min: `BROWSERBASE_API_KEY and BROWSERBASE_PROJECT_ID env vars not set , browser.ts threw errors on startup`
- 1 min: `Two ESLint warnings: unused variables 'url' and 'hasInput' in the new mock code`

Attempt 2:

- 2 min: `Node.js 18 (v18.19.1) is incompatible with Next.js 16 which requires >=20.9.0`
- 4 min: `BROWSERBASE_API_KEY, BROWSERBASE_PROJECT_ID, and ANTHROPIC_API_KEY are required by the real app but unavailable in this container`
- 2 min: `Playwright Chromium browser not installed by npm`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
