# waha

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/devlikeapro/waha, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/waha

## Pinned environment

- Project commit: `55a7d78e3feaf24280fd2a16177ad6187202ea00`
- Test commit: `55a7d78e3feaf24280fd2a16177ad6187202ea00`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 3; wall time 18.1 to 61.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 15 | 61.7 | 7 | 7 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/72e203bc-d527-4039-b8e6-d903b85163cc) |
| 2 | pass with mocks | 92 | 24 | 24.8 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/d88afa7c-83be-4ea3-8970-770981a329cc) |
| 3 | pass with mocks | 92 | 20 | 18.1 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/03735bd9-6fa9-4028-994b-b2033ee4fc71) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Node.js v18 installed, project requires v22+ (v24 per .nvmrc)`
- 5 min: `Yarn 3 shipped by corepack, project needs yarn 4.17.1 for berry PnP compatibility`
- 2 min: `8 unit tests in session.abc.test.ts failed: buildSession() missing media config parameter`
- 15 min: `2 unit tests in PhoneNumbersCacheRepository.test.ts failed: knex+sqlite3 Date handling inconsistency , stores epoch ms as number for onConflict merge but Date.toISOString() string for plain insert, causing TTL comparison to always pass and`
- 8 min: `2 test suites (PixMessage, message.ack.utils) fail to load: @adiwajshing/baileys is ESM-only, Jest won't transform it through transformIgnorePatterns`
- 5 min: `dist/vendor/esm.js compiled await import() to require() which cannot load ESM Baileys`
- 2 min: `All other source files import @adiwajshing/baileys directly; compiled require() calls fail on ESM module`

Attempt 2:

- 2 min: `Node.js v18.19.1 in container but .nvmrc requires v24.11`
- 3 min: `Missing media config in session.abc.test.ts buildSession() , TypeError: Cannot read properties of undefined (reading 'events')`
- 5 min: `PhoneNumbersCacheRepository Date handling broken with SQLite , date comparisons produced wrong results and NaN dates`
- 4 min: `@adiwajshing/baileys is ESM-only, Jest could not parse it , 4 test suites failed with SyntaxError`

Attempt 3:

- 1 min: `Node.js version 18.19.1 too old (needs 22+)`
- 15 min: `knex sqlite3 client stores Date as '[object Object]' string with 'sqlite3' npm package in Jest environment`
- 5 min: `session.abc.test.ts missing required 'media' parameter in test's buildSession() for WhatsappSession constructor`
- 10 min: `ESM-only @adiwajshing/baileys fails to load via require() at runtime and in tests`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
