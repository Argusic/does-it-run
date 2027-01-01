# LoomFlow

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/banmu123/LoomFlow, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/loomflow

## Pinned environment

- Project commit: `2c9dfe0bca4b036671642b37e0b6cc257e47e61a`
- Test commit: `2c9dfe0bca4b036671642b37e0b6cc257e47e61a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 4.7 to 10.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 12 | 4.7 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/fe56ba3b-bd15-4b3f-80d2-201b8c4545d9) |
| 2 | pass | 100 | 10 | 10.3 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/5464f48e-1779-49e2-88c4-aea8eb7259d6) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Node.js v18 does not support 'node:util' 'styleText' export required by Vitest 4.x`

Attempt 2:

- 2 min: `System Node.js is v18 but the project requires Node 20+ (vitest 4 uses rolldown requiring node:util styleText from Node 20+)`
- 2 min: `@rolldown/binding-linux-x64-gnu optional dependency not downloaded by pnpm install via Chinese npm mirror (registry.npmmirror.com)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
