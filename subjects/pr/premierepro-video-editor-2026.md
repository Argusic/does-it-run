# premierepro-video-editor-2026

**Verdict: runs.** Argusic Score 90 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ashirafmulongo332-code/premierepro-video-editor-2026, licensed MIT, written in HTML.

Evidence and recordings: https://argusic.com/subject/premierepro-video-editor-2026

## Pinned environment

- Project commit: `317d4041b36e97009390be4dfd899e57e3125117`
- Test commit: `317d4041b36e97009390be4dfd899e57e3125117`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 2; wall time 1.5 to 2.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.04 | 2.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/80baf601-de8f-4644-b6d5-4bcfe8b2f990) |
| 2 | fail | 80 | 2 | 1.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/0ac05a0e-488f-4766-9486-32fa9edcc217) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `Node.js v18 cannot natively import .ts files (ERR_UNKNOWN_FILE_EXTENSION); the package.json "main" points to src/index.ts with no tsc build step`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
