# Cotal

**Verdict: runs.** Argusic Score 95 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Cotal-AI/Cotal, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/cotal

## Pinned environment

- Project commit: `1793d6c635a81611f416ff6d1ce61a8a868505d4`
- Test commit: `1793d6c635a81611f416ff6d1ce61a8a868505d4`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 7.9 to 10.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 90 | 10 | 10.4 | 2 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/355bed6f-0654-4386-91a9-d133905124b9) |
| 2 | pass | 100 | 32 | 7.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/530a04d2-615b-4152-8387-cdb17ca5512a) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `cotal up preflight refused due to group-writable /home/runner/.local directory (mode 0775) , the nats-server binary path was not protected against other local writers`
- `CI gate-inventory smoke failed with 15 ungated exemptions past their recheckBy date 2026-10-24 , a process/maintenance issue, not a code defect`

Attempt 2:

- 0.5 min: `System Node.js v18 is too old (project requires >=22)`
- 1 min: `nats-server not on PATH for development smoke tests`
- 1 min: `pnpm not available in PATH after npm global install (masked by npm_config_prefix)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
