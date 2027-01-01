# AI-Content-Studio

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/naqashafzal/AI-Content-Studio, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/ai-content-studio

## Pinned environment

- Project commit: `46bd538cd8ac0a7a6338a9af87703637efafccf7`
- Test commit: `46bd538cd8ac0a7a6338a9af87703637efafccf7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4 to 6.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3.5 | 6.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/155fc786-8ee7-41cb-9e52-70ed521e44ba) |
| 2 | pass | 100 | 12 | 4 | 1 | 1 | standard | reviewed on 2026-12-29 | [run](https://argusic.com/run/bc14bc2b-3344-4f3e-a5b0-aa21865675cf) |

## What was observed on a clean machine

Attempt 2:

- 2.5 min: `Node.js v18.19.1 too old for Next.js 16 (requires >=20.9.0)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
