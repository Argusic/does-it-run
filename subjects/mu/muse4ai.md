# muse4ai

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/andrew-babo/muse4ai, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/muse4ai

## Pinned environment

- Project commit: `5efa81de8913379e00fea6d3c329207370e5d8dd`
- Test commit: `5efa81de8913379e00fea6d3c329207370e5d8dd`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 7 to 18.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 2 | 7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/4971c796-6bd0-46fc-9c65-904c18822d8a) |
| 2 | pass | 100 | 5.5 | 18.9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/db539358-0437-4a1f-bef0-2a821fe57c42) |

## What was observed on a clean machine

Attempt 2:

- 3 min: `Node.js 18.19.1 too old: vitest 5.1.2 requires ^22.12.0, rolldown requires ^20.19.0||>=22.12.0, node:sqlite not available`
- 2 min: `rolldown native binding missing: npm did not install @rolldown/binding-linux-x64-gnu optional dep (npm issue #4828)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
