# openwhispr

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/OpenWhispr/openwhispr, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/openwhispr

## Pinned environment

- Project commit: `9d9980ae9042caba963d3b18abea1c6692ae701a`
- Test commit: `9d9980ae9042caba963d3b18abea1c6692ae701a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 18 to 71.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 71.4 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/a7a1dee3-aab0-45dc-9ec9-1d9c1bccff0c) |
| 2 | pass | 100 | 34 | 35 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/7e8924e7-6035-4bb7-84d4-cea77ab33334) |
| 3 | pass | 100 | 1.5 | 18 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/1bf36b41-8438-48d0-975b-eaf5affe216c) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js v18 installed but project requires >=24`
- 20 min: `tsx wraps ESM imports in {default: ...} for CJS test files, breaking destructuring in await import('.ts')`
- `Node --experimental-strip-types does not resolve extensionless relative imports (import './logger' instead of './logger.ts')`
- `JSON imports need import attributes and named exports don't work natively`
- `require('.tsx') for JSX components fails with strip-types`

Attempt 2:

- 1 min: `System Node.js is v18, project requires Node.js >=24. Installed Node 24 binary.`
- 20 min: `TypeScript extensionless imports (e.g. '../utils/languageSupport') fail with Node's --experimental-strip-types. 133 test files use dynamic import() of .ts files that break with tsx loader.`
- 5 min: `EMFILE: too many open files from Vite watchers when running renderer-heavy tests concurrently.`
- 1 min: `better-sqlite3 native binding compiled for Electron's Node.js, not system Node 24. Tests gracefully skip.`

Attempt 3:

- 1 min: `System Node.js is v18 but project requires Node.js >= 24`
- 8 min: `tsx v4 wraps CJS module exports under .default, causing 136+ test files to fail with 'Cannot read properties of undefined'`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
