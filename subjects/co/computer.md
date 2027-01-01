# computer

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/cloudflare/computer, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/computer

## Pinned environment

- Project commit: `e5e28a79d74f1e173006193bf3eeb0d990c98930`
- Test commit: `e5e28a79d74f1e173006193bf3eeb0d990c98930`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 3.7 to 10 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 3.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/024f1b15-8d0c-4f30-869c-207eded908da) |
| 2 | pass | 100 | 4.5 | 5.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/cec29c09-c625-433b-8e24-3411b4e868e1) |
| 3 | pass | 100 | 6 | 10 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/7439730f-c1dd-42f5-a5cb-8f62f46f2a68) |

## What was observed on a clean machine

Attempt 3:

- 2 min: `Node.js v18 installed but project requires Node >=22`
- 1 min: `Missing @rolldown/binding-linux-x64-gnu (npm optional dependency bug)`
- 1 min: `Node v22.0.0 too old for rolldown binding (needs >=22.12.0)`
- 1 min: `Unformatted wrangler cache file caused biome check to fail`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
