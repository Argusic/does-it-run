# mneme

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/slow-stack/mneme, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/mneme

## Pinned environment

- Project commit: `1e9ac51a83fffc6312eabd9936bf02314592afaf`
- Test commit: `1e9ac51a83fffc6312eabd9936bf02314592afaf`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 15.3 to 30.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 30.9 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/217005b2-3787-47e9-899c-ba77170375ee) |
| 2 | pass | 100 | 17 | 15.3 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/4848619b-f80a-41c4-b6dd-a96203e581c5) |

## What was observed on a clean machine

Attempt 1:

- 30 min: `test 1777: libc filter could not find musl variants because npm lockfile v3 has no explicit libc field on linuxmusl packages`
- 2 min: `test 1778: committed runtime-manifest.json out of sync with package-lock.json after node version upgrade`

Attempt 2:

- 2 min: `Node.js 18 (system default) lacks node:sqlite required by the project`
- 15 min: `runAtomically in store.js used db.isTransaction which doesn't exist in Node 22/23's node:sqlite (added in Node 24)`
- `~31 tests fail on Node 22 due to missing zlib.zstdCompressSync/zstdDecompressSync (Node 24+ only)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
