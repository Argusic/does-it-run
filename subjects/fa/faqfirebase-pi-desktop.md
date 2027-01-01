# FaqFirebase/pi-desktop

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/FaqFirebase/pi-desktop, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/faqfirebase-pi-desktop

## Pinned environment

- Project commit: `21ec546f6d52da0310b116897ffe0f876d5e5daf`
- Test commit: `21ec546f6d52da0310b116897ffe0f876d5e5daf`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 5.4 to 8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2.5 | 5.4 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/b3010570-c4db-431c-b558-e1afe1386cfd) |
| 2 | pass | 100 | 12 | 8 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/14edc6bf-9dcc-4692-9aa4-818d617fa10d) |

## What was observed on a clean machine

Attempt 1:

- 1.5 min: `Node.js 18 is too old (deps require Node >=20)`
- 0.5 min: `electron-builder install-app-deps failed due to ESM require() issue with @noble/hashes`

Attempt 2:

- 2 min: `Node.js v18.19.1 (Ubuntu system package) is too old , Electron 43 requires >=22.12.0, and many other deps need >=20`
- 3 min: `electron-builder's app-builder-lib v26.x calls require() on @noble/hashes which is ESM-only, causing ERR_REQUIRE_ESM`
- 1 min: `Electron chrome-sandbox not configured for container (SUID sandbox error)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
