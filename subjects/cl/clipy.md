# clipy

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/clipy-recorder/clipy, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/clipy

## Pinned environment

- Project commit: `84871ff39a7b682f0c76ec6d01cef336b7c269ee`
- Test commit: `84871ff39a7b682f0c76ec6d01cef336b7c269ee`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 1.7 to 2.4 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 2.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/a141b75c-c011-41b0-b5f3-d9f0724781fa) |
| 2 | pass | 100 | 1 | 1.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/09c04935-68f2-4a73-bd00-6bc9abb8a304) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js v18.19.1 below required v20.19 , vitest v4 depends on rolldown which imports node:util.styleText (v21.7+)`

Attempt 2:

- 2 min: `Node.js v18.19.1 below minimum 20.19 , vitest/vite rolldown requires 'node:util' export styleText`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
