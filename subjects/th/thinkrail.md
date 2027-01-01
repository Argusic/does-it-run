# thinkrail

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/JetBrains/thinkrail, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/thinkrail

## Pinned environment

- Project commit: `cd73167a085ec6a7d13799e215fe0fac25cde695`
- Test commit: `cd73167a085ec6a7d13799e215fe0fac25cde695`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 13.9 to 17.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 17.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/03f79cb3-e366-4ae1-a42e-4259416ec981) |
| 2 | pass | 100 | 17 | 17.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/486d1b8b-d006-4fe9-809d-63828aefdbcc) |
| 3 | pass | 100 | 2 | 13.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/eda45011-02bf-4585-8a8f-7e0ccd59bb0e) |

## What was observed on a clean machine

Attempt 2:

- 5 min: `Node.js v18.19.1 below pi requirement (22.19+) and vite requirement (20.19+). Vite build via turbo fails with ReferenceError: CustomEvent`
- 1 min: `unzip missing - bun install via curl failed`

Attempt 3:

- 1 min: `bun not found - project requires bun 1.3.14`
- 0.1 min: `bunx not found - bun run dev invokes bunx via turbo`
- 0.5 min: `node v18.19.1 too old; requires >=22.19`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
