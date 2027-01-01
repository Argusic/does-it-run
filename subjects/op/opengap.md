# opengap

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/open-gitagent/opengap, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/opengap

## Pinned environment

- Project commit: `d7a8e2edb54b942d6b4635cdd8b919ebd23e5da5`
- Test commit: `d7a8e2edb54b942d6b4635cdd8b919ebd23e5da5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 1.2 to 5.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.02 | 5.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/e421e32f-8225-41e9-ba19-e6b3860189f4) |
| 2 | pass | 100 | 0.5 | 1.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/4c983cb8-7770-4686-8a51-22b79f576826) |
| 3 | pass | 100 | 0.1 | 1.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/3f26f848-8647-4a8c-8d42-f21f253e3998) |

## What was observed on a clean machine

Attempt 1:

- 0.1 min: `init --dir fails if directory doesn't exist (doesn't auto-create)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
