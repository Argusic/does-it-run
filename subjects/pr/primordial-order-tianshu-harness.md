# Primordial-Order/Tianshu-harness

**Verdict: runs.** Argusic Score 95 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Primordial-Order/Tianshu-harness, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/primordial-order-tianshu-harness

## Pinned environment

- Project commit: `2d0b22e0b3554686e1e4131f8bdc568ef768e060`
- Test commit: `2d0b22e0b3554686e1e4131f8bdc568ef768e060`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 50.1 to 69.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 10 | 69.7 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/b5091162-afd3-4cee-bddd-4c570360c38c) |
| 2 | pass | 90 | 3 | 50.1 | 4 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/6aa30f5b-a1e7-4786-9478-4373b3c39525) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js v18.19.1 installed but project requires ^24.22.1`
- 2 min: `src/config/provider-presets.ts: 1230 lines > ceiling 1225 in architecture-guards test`
- 2 min: `continuity-feedback.test.ts expected /检查运行环境/ but actual message was about 前缀恢复资格`
- 3 min: `rewind-execution-continuity.test.ts: persist mock missing matchesOaiSessionProjection method`

Attempt 2:

- 2 min: `continuity-feedback.test.ts regex /检查运行环境/ did not match actual guidance text '检查前缀恢复资格'`
- 5 min: `rewind-execution-continuity.test.ts mock persist object missing matchesOaiSessionProjection method called by session-persist-listener.ts:348`
- `sync-public-readme-links.test.ts: scripts/sync-to-public.sh not present in public mirror (ENOENT)`
- `telemetry-priority-wiring.test.ts: AbortError from test abort controller , pre-existing timing issue`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
