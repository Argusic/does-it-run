# ChinaStudyFree

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/tanle-mtr/ChinaStudyFree, licensed NOASSERTION, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/chinastudyfree

## Pinned environment

- Project commit: `27d69c1e4268e9d7ff05d5fccaba76928230a722`
- Test commit: `27d69c1e4268e9d7ff05d5fccaba76928230a722`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4.6 to 6.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 6.6 | 6.4 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/bedb9dfd-239e-41b0-b84e-7244600b8c7e) |
| 2 | pass | 100 | 3.5 | 4.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/ce6e069c-2839-48d0-baf4-8349b62c6725) |

## What was observed on a clean machine

Attempt 1:

- 2.5 min: `Node.js 18.19.1 too old for Next.js 16 (needs >=20.9.0) and vitest 5 (needs >=22.12.0)`
- 0.5 min: `npx picks system Node 18 for Next.js build`

Attempt 2:

- 1.5 min: `Node.js 18.19.1 is too old for Next.js 16 (requires >=20.9.0), causing build failure`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
