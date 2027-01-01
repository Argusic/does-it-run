# SoftwareCopyright-Skill

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Fokkyp/SoftwareCopyright-Skill, licensed AGPL-3.0, written in Python.

Evidence and recordings: https://argusic.com/subject/softwarecopyright-skill

## Pinned environment

- Project commit: `947d5963194bfda8ce57b8b454b486f13359dee4`
- Test commit: `947d5963194bfda8ce57b8b454b486f13359dee4`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 1.4 to 10.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 10 | 10.9 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/37167176-b197-4a1e-b595-127450f1d3c9) |
| 2 | pass | 100 | 0.5 | 1.4 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/942d5148-7169-4a80-bbe2-7dfc59ebf2a3) |
| 3 | pass | 100 | 1 | 1.9 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/b602145f-3a66-48ed-9a92-0e7101ce14e7) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `test_playwright_cli_uses_global_prefix_without_restart: test created .cmd file (Windows) on Linux; npm_global_candidates returns bin/playwright-cli on POSIX, causing test failure`

Attempt 2:

- 0.17 min: `test_playwright_cli_uses_global_prefix_without_restart failed: test created executable at Windows path (prefix/playwright-cli.cmd) but npm_global_candidates on Linux returns prefix/bin/playwright-cli`

Attempt 3:

- 1 min: `Test test_playwright_cli_uses_global_prefix_without_restart failed on Linux: created a .cmd file but Linux npm_global_candidates looks for playwright-cli (no extension)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
