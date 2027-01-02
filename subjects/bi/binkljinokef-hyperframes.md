# binkljinokef/hyperframes

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/binkljinokef/hyperframes, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/binkljinokef-hyperframes

## Pinned environment

- Project commit: `d25a70a49585765942e5cfe6c599a0293937bb8e`
- Test commit: `d25a70a49585765942e5cfe6c599a0293937bb8e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 62.6 to 62.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 50 | 62.6 | 7 | 7 | standard | not yet reviewed | [run](https://argusic.com/run/914a3ebf-6057-43d9-b405-bc604198361d) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js v18.19.1 too old, --experimental-strip-types not supported`
- 2 min: `import.meta.dirname undefined in Node 18 in verify-runtime-pin.mjs`
- 1 min: `import.meta.dirname undefined in Node 18 in package-subpaths.mjs`
- 3 min: `audio/scripts was plain text file instead of symlink to skills`
- 8 min: `binkljinokef-* files missing (renamed to heygen-*) but imports still reference old names`
- 5 min: `bun not installed, unzip not installed, no root access`
- `721 of 13779 tests failed (mostly Chrome, service, timeout, and credential-dependent tests)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
