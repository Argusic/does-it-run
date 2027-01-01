# ralph-claude-code

**Verdict: runs.** Argusic Score 94 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/frankbria/ralph-claude-code, licensed MIT, written in Shell.

Evidence and recordings: https://argusic.com/subject/ralph-claude-code

## Pinned environment

- Project commit: `e8533cc3f00900e6f3f4acf8c8761e1db4a26e47`
- Test commit: `e8533cc3f00900e6f3f4acf8c8761e1db4a26e47`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 11 to 29.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 90 | 0.5 | 13 | 2 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/4833fe3c-670e-4d06-8aaa-e0ccc6b2db4f) |
| 2 | pass with mocks | 92 | 1.5 | 11 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/2e0a5f47-0389-4a65-86d3-a645deb3ae77) |
| 3 | pass | 100 | 3.2 | 29.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/d00b5937-eea5-4864-a198-e5f353d00c66) |

## What was observed on a clean machine

Attempt 1:

- `ralph-setup --help treats --help as a project name instead of showing help`
- 1 min: `ralph-setup requires git user.name/user.email to be configured (non-interactive git commit fails without them)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
