# hunk

**Verdict: runs.** Argusic Score 93.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/modem-dev/hunk, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/hunk

## Pinned environment

- Project commit: `aa23ba29ae233a480b1b3c2c20c1c25018246ee6`
- Test commit: `aa23ba29ae233a480b1b3c2c20c1c25018246ee6`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 13.4 to 36.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 80 | 3 | 36.8 | 1 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/0d4dbe81-6ad7-49f5-a7a8-5abc81c9e0f3) |
| 2 | pass | 100 | 2 | 18.8 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/8282aaea-bf8d-4703-a197-0b36f210b3e5) |
| 3 | pass | 100 | 30 | 13.4 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/ae1f9569-fe4e-4c27-b4cc-6d5815093e76) |

## What was observed on a clean machine

Attempt 1:

- 10 min: `canonical changelog versioning test fails - @changesets/cli@2.31.0 requires Node.js 22+ due to ESM/CJS human-id incompatibility`

Attempt 2:

- 1 min: `bun was not installed`
- 1 min: `test/cli/log.test.ts:106 - Git 2.43 UTC date format mismatch`
- 1 min: `packages/hunk-jj/src/source.test.ts:239 - Jujutsu source failure missing repoRoot in error message`
- 1 min: `packages/hunk/src/session/broker/brokerClient.test.ts - mkdirSync missing mode for metadata directory`

Attempt 3:

- 2 min: `Test test/cli/log.test.ts failed: expected Date format 'Z' but git 2.43.0 outputs '+00:00'`
- 1 min: `Test packages/hunk-jj/src/source.test.ts failed: jj not installed, error message short-circuits before repo root is included`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
