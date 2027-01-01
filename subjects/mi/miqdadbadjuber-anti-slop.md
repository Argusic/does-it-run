# miqdadbadjuber/anti-slop

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/miqdadbadjuber/anti-slop, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/miqdadbadjuber-anti-slop

## Pinned environment

- Project commit: `91f12ec67e9de6043cfd93b846404986ba73c3f4`
- Test commit: `91f12ec67e9de6043cfd93b846404986ba73c3f4`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 1.2 to 11 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 10 | 11 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/3595bcb3-e4d6-4cf8-931a-0780eacb376e) |
| 2 | pass | 100 | 4 | 3.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/bf1f94dc-6816-477e-93f0-cc5834167460) |
| 3 | pass with mocks | 92 | 1 | 1.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/dd61683b-ad9a-4d5c-a528-07b8a2dde122) |

## What was observed on a clean machine

Attempt 1:

- 8 min: `@clack/prompts@1.7.0 uses import { styleText } from 'node:util' which requires Node >= 20.12.0, but container has Node 18.19.1`

Attempt 2:

- 4 min: `CLI crashed with SyntaxError: node:util does not provide 'styleText' on Node 18 , @clack/prompts ^1.7.0 pulls @clack/core 1.4.3 which requires Node >= 20.12`

Attempt 3:

- 8 min: `@clack/core requires Node >= 20.12.0 for node:util.styleText, but container has Node 18.19.1 , crashes the CLI on startup even for --version and --update, which should not need interactive prompts`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
