# caveman

**Verdict: runs with mocks.** Argusic Score 77 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/JuliusBrussee/caveman, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/caveman

## Pinned environment

- Project commit: `95227c7c981aa64e97c2398cb3d704e2612fe4b7`
- Test commit: `95227c7c981aa64e97c2398cb3d704e2612fe4b7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 1; wall time 11.1 to 11.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 77 | 5 | 11.1 | 4 | 1 | standard | reviewed on 2027-01-01 | [run](https://argusic.com/run/88fcba4b-a6a7-41d6-822f-dd514155118c) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node 18.19.1 too old for skills CLI (needs >=22.20)`
- `5 installer tests hang due to pty.spawn in container`
- `Go not installed , cannot run engine/ tests`
- `@caveman-ai/cli requires Node >=22.13, cannot build/test in this env`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
