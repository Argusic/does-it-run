# Luna-Translator

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/VUILabsAI/Luna-Translator, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/luna-translator

## Pinned environment

- Project commit: `7cabf76580f0c31147b7e554b3d6d63d14ea8edf`
- Test commit: `7cabf76580f0c31147b7e554b3d6d63d14ea8edf`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 4.5 to 5.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1.5 | 4.5 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/43557744-760f-4e94-b2ad-670274b19ac7) |
| 2 | fail | 20 | n/a | 4.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/3b0db4c3-3bdd-4c7d-9f72-def6d14a39f2) |
| 3 | pass | 100 | 6 | 5.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/bf6ae5f0-d130-4afe-a386-6e99eca01aa2) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js v18.19.1 is installed but the project requires v22.12+; npm ci warns about unsupported engines`
- 0.5 min: `Go compiler is not installed (go: not found)`

Attempt 3:

- 2 min: `Node.js v18.19.1 was installed but project requires v22.12+. Go was not installed. Third-party API keys (LUNA_API_KEY, DASHSCOPE_API_KEY) are needed for real translation, but demo mode works without them.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
